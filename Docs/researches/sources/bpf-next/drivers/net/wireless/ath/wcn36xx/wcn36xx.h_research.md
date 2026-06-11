# Research: sources/bpf-next/drivers/net/wireless/ath/wcn36xx/wcn36xx.h

Source group: `group-002768-47e8524a1834`
Grouped report: `Docs/researches/groups/group-002768-47e8524a1834_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/wcn36xx/wcn36xx.h`
- Purpose: central driver state/header for WCN36xx, defining debug plumbing, convenience macros, core `vif`/`sta`/device structs, and small helpers.
- Important symbols/config: debug masks and logging macros, channel/listen/power macros (`WCN36XX_HW_CHANNEL`, `WCN36XX_BAND`, etc.), `buff_to_be()`, RF IDs, `struct wcn36xx_vif`, `struct wcn36xx_sta`, `struct wcn36xx`, and `wcn36xx_is_fw_version()`.
- Dependencies/integration: aggregates `hal.h`, `smd.h`, `txrx.h`, `dxe.h`, `pmc.h`, `debug.h`; nearly every WCN36xx compilation unit depends on these shared structures and index conventions.
- Risks/study notes: index semantics are subtle and documented in comments (`sta_index` vs `bss_sta_index`); the shared `hal_buf`/`hal_mutex` pattern makes serialization correctness central; some comments still refer to old `smd_*` naming, so read code over comments.
