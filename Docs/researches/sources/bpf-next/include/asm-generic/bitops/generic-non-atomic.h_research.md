# Research: sources/bpf-next/include/asm-generic/bitops/generic-non-atomic.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/bitops/generic-non-atomic.h`
- Purpose: core non-atomic bit mutation/test helpers used by generic bitops implementations.
- Key symbols: `generic___set_bit`, `generic___clear_bit`, `generic___change_bit`, `generic___test_and_*`, `generic_test_bit`, `generic_test_bit_acquire`, `const_test_bit`; uses `BIT_MASK()`/`BIT_WORD()`.
- Dependencies/integration: only valid via `<linux/bitops.h>`; depends on `linux/bits.h`, `asm/barrier.h`, and `smp_load_acquire()`.
- Risks/study notes: `__`-prefixed mutators are explicitly non-atomic and reorderable; `generic_test_bit()` keeps `volatile` to preserve atomic-read semantics, while `const_test_bit()` intentionally discards it for compile-time optimization.
