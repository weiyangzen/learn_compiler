# Research: sources/bpf-next/include/asm-generic/bitops/non-instrumented-non-atomic.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/bitops/non-instrumented-non-atomic.h`
- Purpose: direct macro mapping from public non-atomic bitop names to `arch_*` implementations when instrumentation is not desired.
- Key symbols: `___set_bit`, `___clear_bit`, `___change_bit`, `___test_and_*`, `_test_bit`, `_test_bit_acquire`.
- Dependencies/integration: consumed after `arch_*` names are defined, typically by `non-atomic.h`.
- Risks/study notes: pure alias layer; no safety checks or barriers are added here.
