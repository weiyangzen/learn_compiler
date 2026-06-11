# Research: sources/bpf-next/drivers/usb/roles/intel-xhci-usb-role-switch.c

Source group: `group-003450-a7de1009c709`
Grouped report: `Docs/researches/groups/group-003450-a7de1009c709_research.md`

## `sources/bpf-next/drivers/usb/roles/intel-xhci-usb-role-switch.c`
- Purpose: Intel SoC-specific USB role-switch driver that flips xHCI/DRD routing using MMIO registers and ACPI-global-lock coordination.
- Important symbols: `DUAL_ROLE_CFG0/CFG1` register definitions and bitfields (`SW_IDPIN`, `SW_VBUS_VALID`, `SW_SWITCH_EN`, `HOST_MODE`); `intel_xhci_usb_set_role()` writes CFG0 then polls CFG1 for completion; `intel_xhci_usb_get_role()` infers role from CFG0 bits; `intel_xhci_usb_probe()` maps MMIO, registers a `software_node`, fills `usb_role_switch_desc`, and enables runtime PM.
- Dependencies: ACPI global lock APIs, runtime PM, MMIO accessors, software node/fwnode support, and the role-switch class API.
- Integration role: a concrete provider of `usb_role_switch` for Intel Cherry Trail/Broxton-style designs where host and gadget paths are switched in platform hardware.
- Risks: `pm_runtime_get_sync()` return value is ignored in set/get paths; `software_node_register()` is global/static here, so lifetime assumptions matter; timeout handling only warns and returns `-ETIMEDOUT`; enable/disable behavior is altered by `sw_switch_disable` firmware property.
- Study notes: the driver intentionally preserves firmware-owned semantics on some systems by not forcing `DRD_CONFIG`/`SW_SWITCH_EN` unless `enable_sw_switch` is true.
