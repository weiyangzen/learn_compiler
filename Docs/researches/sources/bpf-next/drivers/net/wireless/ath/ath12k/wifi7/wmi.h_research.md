# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/wmi.h

Source group: `group-002744-340014469737`
Grouped report: `Docs/researches/groups/group-002744-340014469737_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/wmi.h`
- Purpose: declares the Wi-Fi 7 WMI initialization helpers.
- Important symbols: `ath12k_wifi7_wmi_init_qcn9274()`, `ath12k_wifi7_wmi_init_wcn7850()`.
- Dependencies: requires `struct ath12k_base` and `struct ath12k_wmi_resource_config_arg` from included consumers.
- Integration role: lets `hw.c` store function pointers to per-chip WMI configurators.
- Risks: minimal.
- Study notes: declaration-only companion to `wmi.c`.
