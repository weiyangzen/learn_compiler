# Research: sources/bpf-next/arch/arm/include/asm/fpstate.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/fpstate.h`
Purpose: saved floating-point/IWMMXT process state layout. Important structures are `vfp_hard_struct`, `union vfp_state`, legacy `fp_{hard,soft}_struct`, `iwmmxt_struct`, and `union fp_state`; sizes vary with `CONFIG_VFPv3`, `CONFIG_IWMMXT`, `CONFIG_SMP`, and pre-v6 state fields. Integration role is task context save/restore and ptrace/core-dump ABI support. Risks/study: layout is ABI-sensitive and config-sensitive, especially for VFP register counts.
