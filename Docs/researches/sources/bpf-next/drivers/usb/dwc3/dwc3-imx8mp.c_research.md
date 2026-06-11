# Research: sources/bpf-next/drivers/usb/dwc3/dwc3-imx8mp.c

Source group: `group-003411-cff54a8bc72e`
Grouped report: `Docs/researches/groups/group-003411-cff54a8bc72e_research.md`

## `sources/bpf-next/drivers/usb/dwc3/dwc3-imx8mp.c`
- Purpose: NXP i.MX8MP/i.MX95 platform glue that configures wrapper registers, injects DWC3/XHCI quirks via a software node, populates the `snps,dwc3` child, and mediates system/runtime PM wake behavior.
- Key symbols/config: `struct dwc3_imx8mp`; glue regs `USB_CTRL0/1`; wake regs `USB_WAKEUP_CTRL` and bitfields; DT booleans `fsl,permanently-attached`, `fsl,disable-port-power-control`, `fsl,over-current-active-low`, `fsl,power-active-low`; `dwc3_imx_pre_set_role()` disables DWC3 autosuspend in host mode.
- Dependencies/integration: pulls the child `snps,dwc3` platform device, writes `dwc3->glue_ops`, resumes either `dwc->xhci->dev` or `dwc->dev` from threaded IRQ, and relies on runtime PM plus `device_add_software_node()` for xHCI quirks.
- Risks/study notes: behavior differs when glue MMIO resource 1 is absent; IRQ path dereferences child `dwc3` state during suspend/resume; resume replays glue register config after power loss and uses a fixed 9-10 ms host delay, which is timing-sensitive board integration logic.
