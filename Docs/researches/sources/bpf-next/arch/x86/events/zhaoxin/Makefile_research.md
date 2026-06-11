# Research: sources/bpf-next/arch/x86/events/zhaoxin/Makefile

Source group: `group-000912-1dca7037444f`
Grouped report: `Docs/researches/groups/group-000912-1dca7037444f_research.md`

## `sources/bpf-next/arch/x86/events/zhaoxin/Makefile`
- Purpose: build rule for Zhaoxin perf PMU backend.
- Important symbols/config: always builds `core.o` into this directory’s `obj-y`.
- Dependencies/integration: tied into arch x86 perf build when this subdir is selected.
- Risks/study notes: no conditional objects here; feature gating happens in C/Kconfig, not in this make fragment.
