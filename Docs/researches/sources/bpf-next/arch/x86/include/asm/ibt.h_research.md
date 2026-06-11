# Research: sources/bpf-next/arch/x86/include/asm/ibt.h

Source group: `group-000914-ea8e2dfdd91a`
Grouped report: `Docs/researches/groups/group-000914-ea8e2dfdd91a_research.md`

## `sources/bpf-next/arch/x86/include/asm/ibt.h`
Defines kernel IBT enablement rules, ENDBR helpers/macros, seal suppression metadata, ENDBR generation/recognition helpers, and save/restore hooks. It integrates compiler support, objtool sealing, and runtime instruction inspection; risks are build-mode sensitivity (`__DISABLE_EXPORTS`) and needing exact ENDBR/NOP poison identification.
