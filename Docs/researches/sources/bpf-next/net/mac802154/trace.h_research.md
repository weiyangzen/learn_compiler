# Research: sources/bpf-next/net/mac802154/trace.h

Source group: `group-004099-9c205cb5e094`
Grouped report: `Docs/researches/groups/group-004099-9c205cb5e094_research.md`

## `sources/bpf-next/net/mac802154/trace.h`
- Purpose: trace event schema for driver callbacks and scan events.
- Important symbols: event classes `local_only_evt4`, concrete events like `802154_drv_set_channel`, `802154_drv_set_tx_power`, `802154_scan_event`.
- Dependencies: tracepoint macros, mac802154 internal types, `wpan_phy_name`.
- Integration role: standardized observability for driver operations and scan discovery.
- Risks: event payloads are lean; if debugging LLSEC or RX/TX internals, these tracepoints alone are insufficient.
- Study notes: macros such as `LOCAL_ENTRY/ASSIGN` and `CCA_ENTRY/ASSIGN` keep per-event boilerplate low.
