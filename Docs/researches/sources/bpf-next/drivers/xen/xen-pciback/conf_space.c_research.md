# Research: sources/bpf-next/drivers/xen/xen-pciback/conf_space.c

Source group: `group-003520-9cb1d2d359b8`
Grouped report: `Docs/researches/groups/group-003520-9cb1d2d359b8_research.md`

## `sources/bpf-next/drivers/xen/xen-pciback/conf_space.c`
- Purpose: core engine for virtualizing PCI configuration space in Xen pciback, allowing selected fields to be intercepted, synthesized, or validated instead of directly exposing hardware config space.
- Important symbols/configuration: `xen_pcibk_permissive` module parameter relaxes write protection; helper macros generate raw PCI config read/write wrappers; `xen_pcibk_config_read()` and `xen_pcibk_config_write()` walk `config_fields` overlays.
- Dependencies/integration: depends on per-device `struct xen_pcibk_dev_data` and field descriptors from `conf_space.h`; capability/header/quirk registration populates the linked list of `config_field_entry` records.
- Risks: write behavior is intentionally restrictive and correctness depends on overlapping-field handling, masked merge logic, and duplication checks. In permissive mode, unhandled writes go to hardware directly, which is powerful but dangerous for passed-through devices.
- Study notes: the key design is “read real config, then overlay virtual fields”; writes do the inverse by reading the field, merging guest bits, and invoking field-specific handlers. Cleanup is split between static fields and dynamically allocated quirk fields.
