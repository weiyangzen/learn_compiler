# Research: sources/bpf-next/drivers/usb/dwc3/dwc3-rtk.c

Source group: `group-003411-cff54a8bc72e`
Grouped report: `Docs/researches/groups/group-003411-cff54a8bc72e_research.md`

## `sources/bpf-next/drivers/usb/dwc3/dwc3-rtk.c`
- Purpose: Realtek wrapper that applies SoC-specific register workarounds, optionally registers a userspace-visible role switch, initializes the DWC3 child, and mirrors role changes into both DWC3 and USB2 PHY mux state.
- Key symbols/config: `struct dwc3_rtk`; wrapper regs like `WRAP_CTR_REG`, `WRAP_USB2_PHY_REG`, `WRAP_USB_HMAC_CTR0_REG`; SoC detection via `soc_device_match()` for Kylin/Hercules/Thor; `__get_dwc3_maximum_speed()` inspects child DT `maximum-speed`.
- Dependencies/integration: uses `of_platform_populate`, child lookup for `snps,dwc3`, optional `usb-role-switch` property on the child, and wrapper-side USB2 mux switching before/after `usb_role_switch_set_role()`.
- Risks/study notes: hardware sequencing is board/SoC workaround heavy and encoded as register pokes plus delays (`mdelay(10)`); wrapper-owned role switch may shadow the core’s own role switch, so interaction between `rtk->role_switch` and `rtk->dwc->role_sw` deserves careful trace review.
