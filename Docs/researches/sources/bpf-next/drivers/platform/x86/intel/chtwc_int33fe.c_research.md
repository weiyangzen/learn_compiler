# Research: sources/bpf-next/drivers/platform/x86/intel/chtwc_int33fe.c

Source group: `group-003085-52ffbf5d548d`
Grouped report: `Docs/researches/groups/group-003085-52ffbf5d548d_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/chtwc_int33fe.c`
- Purpose: pseudo-driver for ACPI `INT33FE` that instantiates I2C clients and software nodes for Cherry Trail Type-C/fuel-gauge plumbing.
- Important symbols: software nodes for `max17047`, `fusb302`, `pi3usb30532`, connector/altmode topology; `cht_int33fe_add_nodes()` wires missing firmware graph pieces; DMI gate `cht_int33fe_typec_ids`.
- Dependencies/integration: ACPI/I2C enumeration, regulator presence check, PCI GPU fwnode lookup for DisplayPort child `DD04`, type-C related client drivers.
- Risks/study notes: deliberately works around BIOS defects, including duplicate MAX17047 enumeration; probe can defer on missing mux software node or VBUS regulator; several integration steps depend on external driver registration order.
