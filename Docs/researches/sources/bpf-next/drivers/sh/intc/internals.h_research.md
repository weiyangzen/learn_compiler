# Research: sources/bpf-next/drivers/sh/intc/internals.h

Source group: `group-003284-ee5fe7a4b241`
Grouped report: `Docs/researches/groups/group-003284-ee5fe7a4b241_research.md`

## `sources/bpf-next/drivers/sh/intc/internals.h`
- Purpose: private subsystem header defining encoded-handle bit layout, core internal structs, SMP register addressing helpers, and inter-file prototypes.
- Key symbols/config: `_INTC_MK` and `_INTC_SHIFT/WIDTH/FN/MODE/ADDR_*`; `struct intc_desc_int`, `struct intc_map_entry`, `struct intc_subgroup_entry`; `INTC_REG()` / `SMP_NR()` macros.
- Dependencies/integration: shared by all INTC source files; wraps Linux IRQ-domain, radix-tree, and bus/device types.
- Risks: handle packing only leaves 8 bits each for enable/disable register indices, which is why `core.c` enforces `k <= 256`.
- Study notes: this header is the subsystem’s internal ABI; reading it early makes the rest of the files much easier.
