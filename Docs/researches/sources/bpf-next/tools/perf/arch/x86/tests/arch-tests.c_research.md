# Research: sources/bpf-next/tools/perf/arch/x86/tests/arch-tests.c

Source group: `group-004436-a5756e85652b`
Grouped report: `Docs/researches/groups/group-004436-a5756e85652b_research.md`

## `sources/bpf-next/tools/perf/arch/x86/tests/arch-tests.c`
**Purpose:** Registers x86 test suites. **Key symbols/config:** defines Intel PT and hybrid suites, optional instruction-decoder suite, x86_64-only breakpoint-modify suite, AMD IBS suites, and `suite__x86_topdown`; `arch_tests[]` orders them for discovery. **Dependencies/integration:** central x86 hookup into the perf test harness. **Risks/study notes:** suite presence depends on compile-time feature guards and architecture macros.
