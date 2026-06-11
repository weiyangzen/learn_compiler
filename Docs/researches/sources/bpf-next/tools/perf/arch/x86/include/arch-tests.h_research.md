# Research: sources/bpf-next/tools/perf/arch/x86/include/arch-tests.h

Source group: `group-004436-a5756e85652b`
Grouped report: `Docs/researches/groups/group-004436-a5756e85652b_research.md`

## `sources/bpf-next/tools/perf/arch/x86/include/arch-tests.h`
**Purpose:** Declares x86-specific tests and the arch test-suite list. **Key symbols/config:** prototypes for `rdpmc`, optional instruction-decoder tests, Intel PT tests, breakpoint-modify, AMD IBS tests, hybrid parsing tests, and `DECLARE_SUITE(x86_topdown)`; exports `arch_tests[]`. **Dependencies/integration:** central header for x86 perf test registration. **Risks/study notes:** build-time feature guards (`HAVE_EXTRA_TESTS`) shape which tests exist.
