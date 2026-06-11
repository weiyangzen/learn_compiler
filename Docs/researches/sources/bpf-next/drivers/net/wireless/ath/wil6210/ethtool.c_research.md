# Research: sources/bpf-next/drivers/net/wireless/ath/wil6210/ethtool.c

Source group: `group-002769-12e6232bbbb0`
Grouped report: `Docs/researches/groups/group-002769-12e6232bbbb0_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/wil6210/ethtool.c`
- Implements the driver’s ethtool coalescing API, limited to RX/TX interrupt moderation in microseconds.
- `wil_ethtoolops_get_coalesce()` reads moderation enable/threshold registers under `wil->mutex` and runtime PM. `wil_ethtoolops_set_coalesce()` validates values, rejects monitor mode, stores them in `wil->tx_max_burst_duration` / `wil->rx_max_burst_duration`, then calls `wil->txrx_ops.configure_interrupt_moderation()`.
- Depends on register helpers (`wil_r`), PM runtime, the main mutex, cfg80211’s `get_drvinfo`, and TX/RX ops selected elsewhere.
- Integration role is the user-facing hook for `ethtool -c/-C`, feeding the interrupt programming done in `interrupt.c`.
- Risks: only `*_coalesce_usecs` are honored; other ethtool coalescing fields are ignored. Bad requests dump the raw `struct ethtool_coalesce` for debugging.
