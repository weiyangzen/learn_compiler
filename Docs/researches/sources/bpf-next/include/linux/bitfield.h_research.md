# Research: sources/bpf-next/include/linux/bitfield.h

Source group: `group-003744-8c3cf0fbc314`
Grouped report: `Docs/researches/groups/group-003744-8c3cf0fbc314_research.md`

## `sources/bpf-next/include/linux/bitfield.h`
- Purpose: compile-time checked bitfield packing/extraction helpers, plus endian-aware field encoder/decoder helpers.
- Important symbols: `FIELD_MAX`, `FIELD_FIT`, `FIELD_PREP`, `FIELD_PREP_CONST`, `FIELD_GET`, `FIELD_MODIFY`, lower-case runtime-mask variants `field_prep`/`field_get`, and generated helpers like `u32_encode_bits`, `le32_get_bits`, etc.
- Dependencies: build-bug helpers, type checking, byteorder helpers.
- Integration role: ubiquitous register-field manipulation header used across drivers and core code to avoid hand-rolled shifts/masks.
- Risks: masks must be contiguous and usually compile-time constants for the uppercase API. The macros intentionally fail compilation for zero masks, non-contiguous masks, or oversized constant values. Lower-case variants relax const-ness but lose some static guarantees.
- Study notes: the distinction between shifted field masks and unshifted values is the core mental model. The header is designed to make misuse a compile-time error wherever possible.
