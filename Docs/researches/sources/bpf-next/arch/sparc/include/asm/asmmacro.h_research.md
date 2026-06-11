# Research: sources/bpf-next/arch/sparc/include/asm/asmmacro.h

Source group: `group-000884-e77c5d23eca4`
Grouped report: `Docs/researches/groups/group-000884-e77c5d23eca4_research.md`

## `sources/bpf-next/arch/sparc/include/asm/asmmacro.h`
Purpose: reusable assembly macros for trap prologues and runtime instruction patching. Important symbols: `SAVE_ALL`, `RESTORE_ALL`, `LEON_PI`, `SUN_PI_`. Dependencies: trap entry assembly and `.leon_1insn_patch` section consumers. Integration role: standardizes trap-window setup and LEON-vs-SUN patched MMU-reg instruction selection. Risks/study notes: patch macros rely on special linker/runtime patch infrastructure; ordering of `LEON_PI` before `SUN_PI_` is explicitly required.
