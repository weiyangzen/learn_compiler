# Research: sources/bpf-next/drivers/of/pdt.c

Source group: `group-002940-2955b3dbef62`
Grouped report: `Docs/researches/groups/group-002940-2955b3dbef62_research.md`

## `sources/bpf-next/drivers/of/pdt.c`
- Purpose: alternative tree construction path from Open Firmware/PROM callbacks instead of a flat DTB.
- Important symbols/config: `of_pdt_build_devicetree()`, `of_pdt_create_node()`, `of_pdt_build_tree()`, `of_pdt_build_prop_list()`, arch-specific `of_pdt_build_full_name()` and unique-ID handling.
- Dependencies/integration: depends on caller-provided `struct of_pdt_ops`, early PROM allocator, and then reuses common alias scanning.
- Risks/study notes: property values are early-copied and nul-terminated opportunistically; non-SPARC fallback path fabricates names when `pkg2path()` fails; tree nodes are created directly as live nodes rather than via unflattening.
