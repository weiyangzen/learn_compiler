# Research: sources/bpf-next/drivers/char/agp/isoch.c

Source group: `group-001082-1326850bae7a`
Grouped report: `Docs/researches/groups/group-001082-1326850bae7a_research.md`

## `sources/bpf-next/drivers/char/agp/isoch.c`
- Purpose: AGP 3.5 resource allocation logic for isochronous and non-isochronous nodes behind an AGP 3.x bridge.
- Important symbols: temporary device descriptor `struct agp_3_5_dev`; sort helpers `agp_3_5_dev_list_insert()` / `agp_3_5_dev_list_sort()`; main entry `agp_3_5_enable()`; allocation algorithms `agp_3_5_isochronous_node_enable()` and `agp_3_5_nonisochronous_node_enable()`.
- Dependencies: PCI capability walking and AGP 3.x config register fields (`AGPNISTAT`, `AGPNICMD`, `AGPCMD`, `AGPSTAT`), plus `struct agp_bridge_data`.
- Integration role: called from `agp_generic_enable()` when a bridge reports AGP 3.5 capability; computes request queue and payload settings across all AGP devices under one host bridge.
- Risks: assumes all relevant devices are discoverable by global PCI scan and belong to the same AGP 3.x electrical domain; several calculations divide limited target resources across `ndevs`, so off-by-one/resource exhaustion behavior is important; dynamic list handling is manual.
- Study notes: understand this as policy code, not mapping code: it only distributes AGP bus transaction resources before normal command programming.
