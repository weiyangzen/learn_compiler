# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/wmi.c

Source group: `group-002744-340014469737`
Grouped report: `Docs/researches/groups/group-002744-340014469737_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/wmi.c`
- Purpose: fills WMI resource configuration structs for QCN9274-style devices and WCN7850-style devices.
- Important symbols: `ath12k_wifi7_wmi_init_qcn9274()`, `ath12k_wifi7_wmi_init_wcn7850()`, and the many `config->...` assignments for peers, vdevs, tids, offload resources, chain masks, decap mode, peer metadata version, etc.
- Dependencies: includes `../core.h` and local `wmi.h`; depends on many target constants/macros and service-map bits defined elsewhere.
- Integration role: called via `hw_params->wmi_init` during bring-up so the host advertises resource expectations to firmware per chip family.
- Risks: many values are hardcoded and diverge sharply by chip. WCN7850 uses much smaller limits and forces native Wi-Fi decap; QCN9274 scales by radio count and conditionally uses RAW mode. Incorrect peer metadata version selection would break host/firmware ABI.
- Study notes: this file is a compact summary of firmware-facing capacity assumptions. Compare the two init functions to understand how resource budgets shrink on client-class hardware.
