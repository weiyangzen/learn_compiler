# Research: sources/bpf-next/include/asm-generic/bitops/instrumented-non-atomic.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/bitops/instrumented-non-atomic.h`
- Purpose: instrumented wrappers for non-atomic bitops, including special KCSAN handling for read-modify-write races.
- Key symbols: `___set_bit`, `___clear_bit`, `___change_bit`, `___test_and_*`, `_test_bit`, `_test_bit_acquire`, private `__instrument_read_write_bitop()`.
- Dependencies/integration: depends on `linux/instrumented.h`, `CONFIG_KCSAN_ASSUME_PLAIN_WRITES_ATOMIC`, and arch `arch___*`/`arch_test_bit*`.
- Risks/study notes: instrumentation strategy changes under KCSAN config, so race reports differ by build; `_test_bit*` are treated as atomic reads even though this header is “non-atomic”.
