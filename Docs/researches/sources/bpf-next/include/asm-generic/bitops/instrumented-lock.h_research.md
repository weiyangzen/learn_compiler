# Research: sources/bpf-next/include/asm-generic/bitops/instrumented-lock.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/bitops/instrumented-lock.h`
- Purpose: instrumented wrappers for lock-style bit operations with acquire/release semantics.
- Key symbols: `clear_bit_unlock`, `__clear_bit_unlock`, `test_and_set_bit_lock`, `xor_unlock_is_negative_byte`.
- Dependencies/integration: depends on `linux/instrumented.h` and arch-provided `arch_*` lock bitops; used by bit-lock and folio wait/unlock paths.
- Risks/study notes: `__clear_bit_unlock` is non-atomic despite release semantics; `xor_unlock_is_negative_byte()` assumes bit 7 carries waiter state.
