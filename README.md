# dsh-flash-mem-mon

Performance monitor provider for [dsh-flash](https://github.com/tcgbp/dsh-flash) — registers a host-performance-alert provider (RSS absolute thresholds, RSS growth rate, Major GC frequency) via `ctx.get('dshFlashAlerts')` and exposes `/memory-trend` for trend sparklines.

## Installation

```bash
dsh plugin --profile <profile> add dsh-flash-mem-mon
```

Requires `dsh-flash >=1.0.0` (provides `dshFlashAlerts` and `quickControl` services).

## Configuration

All settings are live-editable (volatile) and take effect immediately:

| Setting | Default | Description |
|---|---|---|
| `memThresholdWarning` | 512 MB | RSS absolute-value threshold — the single warning severity (fires when RSS ≥ threshold) |
| `memPollBase` | 60000 ms | Base polling interval |
| `memPollMin` | 2000 ms | Minimum polling interval |
| `gcThreshold` | 0.5 /min | Major GC frequency alert threshold (events/min over the last 5 min); an early warning that is suppressed while an RSS (absolute or growth) alert is active. Set 0 to disable |
| `memGrowthAlertPerMin` | 1 MB/min | RSS growth-rate (linear-regression slope) alert threshold, applied with trend = up |

## Architecture

This is a **companion plugin** following the same two-half pattern as `dsh-flash-net-mon`:

- **Host half** (`src/index.ts` → tsc → `dist/index.js`): Memory trend ring buffer, GC observer, `/memory-trend` HTTP route
- **Client half** (`lib/client.js`): Alert provider, enable toggle, config modal with sparkline, i18n via DSH's `locale` service

## License

Apache-2.0
