# Research: sources/bpf-next/tools/perf/arch/arm/Makefile

Source group: `group-004435-075b4c149a16`
Grouped report: `Docs/researches/groups/group-004435-075b4c149a16_research.md`

## `sources/bpf-next/tools/perf/arch/arm/Makefile`
- Purpose: ARM perf arch fragment.
- Important symbols/config: `PERF_HAVE_JITDUMP := 1`.
- Dependencies: inherited perf build system.
- Integration role: advertises JIT dump support for ARM builds.
- Risks/study notes: no other arch-local knobs here.
