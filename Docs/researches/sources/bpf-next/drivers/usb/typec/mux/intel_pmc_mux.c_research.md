# Research: sources/bpf-next/drivers/usb/typec/mux/intel_pmc_mux.c

Source group: `group-003461-b0b0e1f6f4fd`
Grouped report: `Docs/researches/groups/group-003461-b0b0e1f6f4fd_research.md`

## `sources/bpf-next/drivers/usb/typec/mux/intel_pmc_mux.c`
- Purpose: Intel PMC firmware-controlled Type-C mux/role-switch driver for ACPI platforms, with support for USB, DP, Thunderbolt, USB4, HPD, and debugfs status inspection.
- Important symbols/configuration: `pmc_usb_command()` wraps SCU IPC messaging with retry-on-busy. `pmc_usb_mux_dp()`, `pmc_usb_mux_tbt()`, and `pmc_usb_mux_usb4()` translate Type-C state objects into PMC OOB protocol packets. `pmc_usb_register_port()` creates one orientation switch, one mux, and one `usb_role_switch` per child fwnode, using `usb2-port-number`, `usb3-port-number`, optional `sbu-orientation`, and optional `hsl-orientation`.
- Dependencies/integration: ACPI device discovery, Intel SCU IPC, IOM MMIO status registers, Type-C switch/mux class, USB role switch, DP/TBT/USB4 protocol headers, debugfs, DRM AUX bridge awareness only indirectly through altmode data.
- Risks: correctness depends on matching platform-specific IOM register layout tables. Several hardware-family branches distinguish TBT-style vs non-TBT-style PMC behavior. Multi-port cleanup is manual and assumes partial-registration order.
- Study notes: this is the most platform-firmware-heavy implementation in the set; the important mental model is “Type-C core emits abstract state, PMC driver encodes it into SoC mailbox/MMIO commands.”
