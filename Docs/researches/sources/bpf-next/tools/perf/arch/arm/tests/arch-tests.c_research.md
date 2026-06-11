# Research: sources/bpf-next/tools/perf/arch/arm/tests/arch-tests.c

Source group: `group-004435-075b4c149a16`
Grouped report: `Docs/researches/groups/group-004435-075b4c149a16_research.md`

## `sources/bpf-next/tools/perf/arch/arm/tests/arch-tests.c`
- Purpose: registers ARM-specific perf tests.
- Important symbols: `arch_tests[]` includes `suite__dwarf_unwind` conditionally and always `suite__vectors_page`.
- Dependencies: test harness headers.
- Integration role: discovery list consumed by perf tests framework.
- Risks/study notes: compile-time gating means unwind coverage disappears silently if DWARF unwind support is off.
