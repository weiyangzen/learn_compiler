# Research: sources/bpf-next/drivers/usb/typec/port-mapper.c

Source group: `group-003462-e215f59fba29`
Grouped report: `Docs/researches/groups/group-003462-e215f59fba29_research.md`

## `sources/bpf-next/drivers/usb/typec/port-mapper.c`
- **Purpose:** ACPI-only utility that maps a Type-C connector device to sibling ACPI devices sharing the same `_PLD`, then binds them with the component framework.
- **Key symbols/config:** `typec_link_ports()` scans all ACPI devices via `acpi_bus_for_each_dev()`, uses `pld_crc` matching, and builds a `component_match`. `typec_port_match()` can also add USB4-port matching if the ACPI node exposes `usb4-host-interface`.
- **Dependencies/integration:** Depends on ACPI companion data, the Linux component framework, and helper matchers like `device_match_fwnode()` and `usb4_usb3_port_match()`.
- **Risks:** Matching is heuristic on shared `_PLD` CRC, which may be ambiguous if firmware reuses physical-location data across unrelated devices. Commented limitation: one component master per connector currently constrains expansion.
- **Study notes:** The file does not create policy; it only wires connector objects to other device objects so they can bind/unbind together.
