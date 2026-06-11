# Research: sources/bpf-next/drivers/bus/fsl-mc/dprc.c

Source group: `group-001076-254c3f45bf81`
Grouped report: `Docs/researches/groups/group-001076-254c3f45bf81_research.md`

## `sources/bpf-next/drivers/bus/fsl-mc/dprc.c`
- Purpose: Management Complex command wrapper API for DPRC containers, including object enumeration, IRQ programming, connection queries, and version-aware command selection.
- Important symbols/config: cached API version globals `dprc_major_ver/minor_ver`; core calls like `dprc_open/close/get_attributes/get_obj_count/get_obj`; interrupt controls `dprc_set_irq*`; versioned behavior in `dprc_reset_container()` and `dprc_get_obj_region()`.
- Dependencies/integration: foundational protocol layer consumed by `dprc-driver.c`; all behavior is mediated through MC command encoding/decoding and little-endian response structs from private headers.
- Risks/study notes: the static version cache is global, not per-MC-instance; command-ID selection changes with firmware API version, so compatibility logic here is central to any MC firmware study.
