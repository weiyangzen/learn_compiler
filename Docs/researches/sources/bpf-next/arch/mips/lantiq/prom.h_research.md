# Research: sources/bpf-next/arch/mips/lantiq/prom.h

Source group: `group-000791-96cb93fed864`
Grouped report: `Docs/researches/groups/group-000791-96cb93fed864_research.md`

## `sources/bpf-next/arch/mips/lantiq/prom.h`
Purpose: shared Lantiq SoC descriptor and init declarations.

Important symbols/configuration: `struct ltq_soc_info` fields for name, revision, compatible string, type, and pretty `sys_type`; declarations for `ltq_soc_detect()` and `ltq_soc_init()`.

Dependencies/integration: consumed by common/family PROM and sysctrl code.

Risks: `name`/`compatible` are mutable pointers, not const.

Study notes: the SoC descriptor is the central handoff object between detection and generic platform code.
