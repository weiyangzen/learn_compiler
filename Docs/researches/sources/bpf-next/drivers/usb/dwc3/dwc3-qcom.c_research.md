# Research: sources/bpf-next/drivers/usb/dwc3/dwc3-qcom.c

Source group: `group-003411-cff54a8bc72e`
Grouped report: `Docs/researches/groups/group-003411-cff54a8bc72e_research.md`

## `sources/bpf-next/drivers/usb/dwc3/dwc3-qcom.c`
- Purpose: newer Qualcomm glue that embeds `struct dwc3`, calls `dwc3_core_probe()` directly, and connects Qualcomm wrapper-specific role/VBUS/wake/ICC logic through `glue_ops` and generic PM helpers.
- Key symbols/config: `struct dwc3_qcom` with embedded `struct dwc3 dwc`; `dwc3_qcom_glue_ops` implements `pre_set_role` and `pre_run_stop`; uses `DWC3_DEFAULT_PROPERTIES`, `dwc3_pm_suspend/resume`, `dwc3_runtime_suspend/resume/idle`.
- Dependencies/integration: depends on `core.h`/`glue.h` internal APIs rather than OF child population; still manages QSCRATCH, clocks, resets, named wake IRQs, and interconnect paths, but role notifications now flow from DWC3 core callbacks instead of extcon.
- Risks/study notes: probe manually slices the main MEM resource to map the QSCRATCH subregion (`SDM845_QSCRATCH_BASE_OFFSET/SIZE`), so SoC layout assumptions are baked in; `dwc3_qcom_set_role_notifier()` toggles VBUS override based on previous/current role and runtime PM availability, making role-switch ordering worth studying closely.
