# Research: sources/bpf-next/arch/mips/include/asm/bitops.h

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/include/asm/bitops.h`
Purpose: atomic/non-atomic bit operations plus bit-scan helpers for MIPS. Key symbols: `set_bit`, `clear_bit`, `change_bit`, `test_and_*`, `xor_unlock_is_negative_byte`, `__fls`, `__ffs`, `fls`, `ffs`. Dependencies/integration: LL/SC paths use ISA-dependent `ins/ext` optimizations and fall back to slow helpers when LL/SC is unavailable; also integrates generic bitops layers. Risks/study: `__clear_bit_unlock` is only safe when no other CPU can modify other bits in the same word; ordering relies on LL/SC/barrier configuration.
