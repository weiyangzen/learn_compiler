# Research: sources/bpf-next/drivers/parisc/iosapic_private.h

Source group: `group-002942-83378366cc42`
Grouped report: `Docs/researches/groups/group-002942-83378366cc42_research.md`

## `sources/bpf-next/drivers/parisc/iosapic_private.h`
- Purpose: private type and bitfield definitions for the PA-RISC IO-SAPIC implementation.
- Important symbols/config: `struct irt_entry` models firmware interrupt-routing entries; `struct vector_info` holds per-INTIN runtime state including EOI address/data and allocated CPU IRQ; `struct iosapic_info` represents one IO-SAPIC instance and its vector table. Macros define routing-table encodings and polarity/trigger semantics.
- Dependencies: used only by `iosapic.c` in this subset.
- Integration role: data-model backbone for translating firmware routing data into programmed IO-SAPIC state.
- Risks: layout and bit definitions must match firmware tables exactly; fields are packed for 64-bit friendliness but not explicitly `__packed`, so ABI assumptions remain source-level.
- Study notes: read before the main IO-SAPIC logic; most of `iosapic.c` manipulates these structures directly.
