# Research: sources/bpf-next/drivers/usb/dwc3/dwc3-st.c

Source group: `group-003411-cff54a8bc72e`
Grouped report: `Docs/researches/groups/group-003411-cff54a8bc72e_research.md`

## `sources/bpf-next/drivers/usb/dwc3/dwc3-st.c`
- Purpose: STMicroelectronics glue that programs syscfg/static DRD mode, resets glue logic, configures VBUS signal muxing, and instantiates a DWC3 child.
- Key symbols/config: `struct st_dwc3`; glue regs `CLKRST_CTRL`, `USB2_VBUS_MNGMNT_SEL1`; syscfg bitfield mask `USB3_CONTROL_MASK` with static host/device selection bits; `st,syscfg` phandle plus `syscfg-reg` resource provide the external control register.
- Dependencies/integration: uses syscon `regmap`, named resets `powerdown` and `softreset`, `usb_get_dr_mode()` from the child device, and `of_platform_populate()` for the core.
- Risks/study notes: comments say OTG/dual-role are unsupported here even though the DWC3 IP is DRD-capable; `USB3_CONTROL_MASK` is used as a preserve/clear mask rather than a plain bitmask, so reading the register programming intent carefully matters.
