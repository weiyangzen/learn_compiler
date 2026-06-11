# Research: sources/bpf-next/drivers/mfd/mfd-core.c

Source group: `group-002292-d906b1130339`
Grouped report: `Docs/researches/groups/group-002292-d906b1130339_research.md`

## `sources/bpf-next/drivers/mfd/mfd-core.c`
- Central MFD infrastructure: allocates child `platform_device`s from `mfd_cell` descriptions, maps MEM/IRQ resources relative to parent resources or IRQ domains, propagates OF/ACPI/software-node metadata, registers supply aliases, and implements add/remove plus `devm_mfd_add_devices()`.
- This file defines the integration contract all the other MFD roots rely on. Study notes: `mfd_match_of_node_to_dev()` enforces one OF child node per created device via a global list, IRQ resources are remapped through either `irq_base` or `irq_create_mapping(domain, ...)`, and partial failure unwinds by removing all previously added children.
