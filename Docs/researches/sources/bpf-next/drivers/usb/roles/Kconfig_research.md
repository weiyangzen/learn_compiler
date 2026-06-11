# Research: sources/bpf-next/drivers/usb/roles/Kconfig

Source group: `group-003450-a7de1009c709`
Grouped report: `Docs/researches/groups/group-003450-a7de1009c709_research.md`

## `sources/bpf-next/drivers/usb/roles/Kconfig`
- Purpose: Kconfig entry point for the USB role-switch subsystem and the Intel xHCI-backed role-switch driver.
- Important configuration: `USB_ROLE_SWITCH` builds the common class/module (`roles.ko`); `USB_ROLES_INTEL_XHCI` depends on `ACPI && X86` and builds `intel-xhci-usb-role-switch`.
- Dependencies: Kconfig ties role-switch support to platforms with dual-role USB topology or separate mux/switch hardware.
- Integration role: gates compilation of both the common class in `class.c` and the Intel implementation.
- Risks: no hidden selects for general USB core are shown here, so enabling this only adds the role-switch layer; platform drivers must still register switches explicitly.
- Study notes: the help text clarifies the model: the “switch” may be embedded in a DRD controller or may be an external mux.
