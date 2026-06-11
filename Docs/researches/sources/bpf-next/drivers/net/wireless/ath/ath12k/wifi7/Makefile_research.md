# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/Makefile

Source group: `group-002742-bee3e9afc54f`
Grouped report: `Docs/researches/groups/group-002742-bee3e9afc54f_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/Makefile`
- Purpose: kbuild manifest for the separate Wi-Fi 7 ath12k module/object set.
- Important symbols/config: builds `ath12k_wifi7.o` when `CONFIG_ATH12K` is enabled; `ahb.o` is added only under `CONFIG_ATH12K_AHB`.
- Dependencies: pulls together bus support (`pci.o`, optional `ahb.o`), WMI/MHI/CE/HAL/DP layers, and per-chip HAL backends (`hal_qcn9274.o`, `hal_wcn7850.o`, `hal_qcc2072.o`).
- Integration role: defines the physical linkage boundary for the Wi-Fi 7-specific implementation split away from the generic ath12k tree.
- Risks: object ordering matters for symbol resolution and init/exit registration, though nothing unusual is visible here.
- Study notes: the explicit Wi-Fi 7 subtree suggests an architecture-specific fork of core datapath/HAL code rather than small per-chip overlays.
