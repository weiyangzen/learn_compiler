# Research: sources/bpf-next/include/asm-generic/param.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/param.h`
- Purpose: kernel timer-frequency constants layered over UAPI values.
- Key symbols: `HZ = CONFIG_HZ`, `USER_HZ = __USER_HZ`, `CLOCKS_PER_SEC`.
- Dependencies/integration: used widely by scheduler/time accounting and userspace-visible conversions.
- Risks/study notes: `HZ` here is internal kernel rate, not always equal to user-facing timing granularity.
