# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/core.h

Source group: `group-002742-bee3e9afc54f`
Grouped report: `Docs/researches/groups/group-002742-bee3e9afc54f_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/core.h`
- Purpose: tiny declaration header for Wi-Fi 7 architecture init/deinit hooks.
- Important symbols/config: `ath12k_wifi7_arch_init()` and `ath12k_wifi7_arch_deinit()`.
- Dependencies: requires `struct ath12k_base` from surrounding includes.
- Integration role: used by bus-specific probe code to hand off into common Wi-Fi 7 datapath allocation logic.
- Risks: none.
- Study notes: this header marks the boundary between bus glue and shared Wi-Fi 7 core.
