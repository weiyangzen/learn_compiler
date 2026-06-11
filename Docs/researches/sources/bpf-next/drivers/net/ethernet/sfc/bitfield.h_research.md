# Research: sources/bpf-next/drivers/net/ethernet/sfc/bitfield.h

Source group: `group-002635-538f91e4b750`
Grouped report: `Docs/researches/groups/group-002635-538f91e4b750_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/bitfield.h`
Purpose: generic little-endian bitfield packing/unpacking layer for Solarflare register and descriptor formats up to 128 bits wide.

- Important symbols/config: little-endian container types `efx_{d,q,o}word_t`, extraction macros `EFX_{D,Q,O}WORD_FIELD*`, population macros `EFX_POPULATE_*`, in-place setters `EFX_SET_*`, and mask helpers `EFX_MASK{32,64}`.
- Dependencies: endian conversion helpers, `BITS_PER_LONG`, and field descriptor macros of the form `FIELD_LBN` / `FIELD_WIDTH`.
- Integration role: shared ABI tooling across the SFC driver; it abstracts register/DMA layout handling so higher-level code can define symbolic fields instead of manual shifts.
- Visible risks: macro usage is dense and side-effect-prone if callers pass expressions with repeated evaluation costs; `EFX_INSERT_FIELDS_NATIVE` is fixed to 19 field/value pairs, which is powerful but rigid and hard to debug.
- Study notes: 64-bit and 32-bit implementations are selected by `BITS_PER_LONG` for efficiency, but the wire/storage representation remains little-endian throughout. The header is foundational for descriptor correctness and worth reading alongside any specific register-field definition headers.
