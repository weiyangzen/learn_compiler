# Research: sources/bpf-next/tools/perf/arch/powerpc/tests/arch-tests.c

Source group: `group-004436-a5756e85652b`
Grouped report: `Docs/researches/groups/group-004436-a5756e85652b_research.md`

## `sources/bpf-next/tools/perf/arch/powerpc/tests/arch-tests.c`
**Purpose:** Registers PowerPC-specific perf tests. **Key symbols/config:** `arch_tests[]` currently exposes only `suite__dwarf_unwind` when `HAVE_DWARF_UNWIND_SUPPORT` is enabled. **Dependencies/integration:** test harness discovery table. **Risks/study notes:** very small surface; platform coverage depends on config.
