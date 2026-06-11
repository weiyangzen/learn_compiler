# Research: sources/bpf-next/include/asm-generic/bitops/le.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/bitops/le.h`
- Purpose: little-endian bit numbering adapters over native bitops.
- Key symbols/config: `BITOP_LE_SWIZZLE` differs for `__LITTLE_ENDIAN` vs `__BIG_ENDIAN`; wrappers like `test_bit_le`, `set_bit_le`, `test_and_set_bit_le`.
- Dependencies/integration: depends on `asm/types.h`, `asm/byteorder.h`, and base bitops (`test_bit`, `set_bit`, `__set_bit`, etc.).
- Risks/study notes: on big-endian systems the XOR swizzle remaps bit indices within bytes; callers must use these only for little-endian on-memory bit layouts.
