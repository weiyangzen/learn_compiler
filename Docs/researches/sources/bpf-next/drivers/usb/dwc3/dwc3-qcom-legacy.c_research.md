# Research: sources/bpf-next/drivers/usb/dwc3/dwc3-qcom-legacy.c

Source group: `group-003411-cff54a8bc72e`
Grouped report: `Docs/researches/groups/group-003411-cff54a8bc72e_research.md`

## `sources/bpf-next/drivers/usb/dwc3/dwc3-qcom-legacy.c`
- Purpose: legacy Qualcomm wrapper that still instantiates DWC3 as an OF child and manages QSCRATCH, extcon-based VBUS override, wake IRQs, clocks, resets, and interconnect voting around it.
- Key symbols/config: `struct dwc3_qcom`; QSCRATCH regs for VBUS override and UTMI/PIPE selection; per-port wake IRQ slots; interconnect bandwidth presets; property `qcom,select-utmi-as-pipe-clk`; optional `wakeup-source`.
- Dependencies/integration: uses extcon for legacy role approximation, direct child lookup via `of_get_compatible_child(...,"snps,dwc3")`, interconnect APIs, named wake IRQs, and a layering violation through `platform_get_drvdata(qcom->dwc3)` to inspect `struct dwc3`.
- Risks/study notes: this is transitional code and explicitly violates layering to inspect host/xHCI state; suspend wake logic depends on USB2 line-state IRQ polarity chosen from current port speed; compare with `dwc3-qcom.c` to understand what moved into generic core/glue APIs.
