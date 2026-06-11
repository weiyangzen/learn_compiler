# Research: sources/bpf-next/include/asm-generic/bitops/instrumented-atomic.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/bitops/instrumented-atomic.h`
- Purpose: sanitizer/KCSAN-instrumented wrappers around atomic bitops.
- Key symbols: `set_bit`, `clear_bit`, `change_bit`, `test_and_set_bit`, `test_and_clear_bit`, `test_and_change_bit`; instrumentation via `instrument_atomic_*` and ordering via `kcsan_mb()`.
- Dependencies/integration: requires arch headers to define `arch_*` bitops; plugs instrumentation into the public atomic bitop API.
- Risks/study notes: ordering semantics are documented here, but correctness still depends on the `arch_*` implementations matching those guarantees.
