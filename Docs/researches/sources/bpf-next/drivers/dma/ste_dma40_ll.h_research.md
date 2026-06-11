# Research: sources/bpf-next/drivers/dma/ste_dma40_ll.h

Source group: `group-001271-7937b63265cc`
Grouped report: `Docs/researches/groups/group-001271-7937b63265cc_research.md`

## `sources/bpf-next/drivers/dma/ste_dma40_ll.h`
- Purpose: shared hardware register map, bitfield definitions, LLI structure layouts, and helper prototypes for the DMA40 driver.
- Important symbols: register offsets (`D40_DREG_*`, `D40_CHAN_REG_*`), event/group mapping macros, LCSP bitfields, `struct d40_phy_lli`, `struct d40_log_lli`, `struct d40_log_lli_full`, `enum d40_lli_flags`.
- Dependencies: this header is hardware-ABI-sensitive and is consumed directly by both `ste_dma40.c` and `ste_dma40_ll.c`.
- Integration role: defines the binary layout DMA hardware fetches from memory; struct size/alignment comments are operational requirements, not documentation only.
- Risks: editing offsets/bitfields or struct layout incorrectly will corrupt hardware programming; there is a visible comment/prototype naming mismatch around `d40_log_cfg()` output (`lcsp2` in prototype comment vs LCSP3 usage in code).
- Study notes: distinguish physical register semantics from logical-memory semantics even when field names are reused; LCPA/LCLA structures are central to understanding logical transfer reload behavior.
