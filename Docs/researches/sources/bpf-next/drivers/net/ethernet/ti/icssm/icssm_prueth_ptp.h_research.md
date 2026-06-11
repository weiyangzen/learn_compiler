# Research: sources/bpf-next/drivers/net/ethernet/ti/icssm/icssm_prueth_ptp.h

Source group: `group-002669-a38e9c1c2673`
Grouped report: `Docs/researches/groups/group-002669-a38e9c1c2673_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/icssm/icssm_prueth_ptp.h`
- Pure offset/ABI header for PRU shared-memory PTP state. It names RX/TX timestamp slots, control bytes, sync-generation fields, and small helper functions to compute per-port/per-event offsets.
- Important symbols: the `TIMESYNC_*`, `TX_*_TIMESTAMP_OFFSET_*`, and `PRUETH_PTP_TS_*` constants; `icssm_prueth_tx_ts_offs_get()` and `icssm_prueth_tx_ts_notify_offs_get()` encode the offset pattern.
- Dependencies: generic kernel macros like `BIT()`, otherwise this is self-contained.
- Integration role: `icssm_prueth.c` uses these offsets to initialize shared RAM for firmware-managed PTP behavior; other timestamping code outside the prompt likely reads/writes the same region.
- Risks/study notes: entirely firmware-ABI-coupled. Any offset drift between driver and PRU firmware would silently corrupt timestamp/control state.
