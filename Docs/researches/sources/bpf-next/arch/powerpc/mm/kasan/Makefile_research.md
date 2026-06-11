# Research: sources/bpf-next/arch/powerpc/mm/kasan/Makefile

Source group: `group-000836-17f78338ea06`
Grouped report: `Docs/researches/groups/group-000836-17f78338ea06_research.md`

## `sources/bpf-next/arch/powerpc/mm/kasan/Makefile`
- Purpose: KASAN object selection for PowerPC MM sub-architectures.
- Important symbols/config: disables sanitizer/instrumentation on these files (`KASAN_SANITIZE := n`, `KCOV_INSTRUMENT := n`), selects `init_32.o`, `8xx.o`, `book3s_32.o`, `init_book3s_64.o`, `init_book3e_64.o`.
- Dependencies/integration: build-time routing only; ensures early KASAN setup code is not self-instrumented.
- Risks/study notes: changes here alter which architecture-specific init path is linked; the “no instrumentation” lines are mandatory for bootstrap code.
