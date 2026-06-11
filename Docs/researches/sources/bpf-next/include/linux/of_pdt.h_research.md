# Research: sources/bpf-next/include/linux/of_pdt.h

Source group: `group-003794-6514b2114d5b`
Grouped report: `Docs/researches/groups/group-003794-6514b2114d5b_research.md`

## `sources/bpf-next/include/linux/of_pdt.h`
- Alternative tree-building interface for PROM-backed Open Firmware systems. Rather than consuming a flat blob, it defines callback ops for querying firmware properties and topology live.
- Important symbols/config: `struct of_pdt_ops`, `prom_early_alloc()`, and `of_pdt_build_devicetree()`. The ops cover property enumeration, property length/value fetches, child/sibling traversal, and path conversion.
- Dependencies/integration: integrates with firmware PROM services and feeds the kernel’s `device_node` representation.
- Risks/study notes: property iteration assumes a fixed 32-byte temporary buffer for names via `nextprop()`. This path is specialized and firmware-callback driven, so review alongside platform PROM code rather than generic FDT logic.
