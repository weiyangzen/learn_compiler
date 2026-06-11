# Research: sources/bpf-next/drivers/staging/most/dim2/reg.h

Source group: `group-003341-a074012132e2`
Grouped report: `Docs/researches/groups/group-003341-a074012132e2_research.md`

## `sources/bpf-next/drivers/staging/most/dim2/reg.h`
Purpose: DIM2 register layout and bitfield definitions.

- Important symbols: `struct dim2_regs` provides the MMIO layout; enums define bit positions/masks for MLBC/MIEN/ACTL/HCTL plus table-field encodings for CDT/ADT/CAT.
- Dependencies: Linux `u32` types.
- Integration role: hardware description consumed by `hal.c` for all MMIO operations and control-table programming.
- Risks: the struct assumes the device register block matches this exact word-oriented layout; mistakes here would corrupt all table accesses. `DIM2_MASK(n)` relies on 32-bit semantics.
- Study notes: CAT/CDT/ADT bit definitions make the channel-programming scheme in `hal.c` much easier to follow; channel addresses are encoded in even-numbered slots with `CAT_CL_MASK`.
