# Research: sources/bpf-next/arch/powerpc/kernel/head_booke.h

Source group: `group-000820-3e1ef571f66d`
Grouped report: `Docs/researches/groups/group-000820-3e1ef571f66d_research.md`

## `sources/bpf-next/arch/powerpc/kernel/head_booke.h`
Purpose: macro library for Book E exception entry/return, stack selection for normal/critical/mcheck/debug priority levels, KVM interception points, and standard vector definitions. Important symbols/macros are `NORMAL_EXCEPTION_PROLOG`, `EXC_LEVEL_EXCEPTION_PROLOG`, `SYSCALL_ENTRY`, `DATA_STORAGE_EXCEPTION`, `INSTRUCTION_STORAGE_EXCEPTION`, `CRITICAL_EXCEPTION`, `MCHECK_EXCEPTION`, `DEBUG_DEBUG_EXCEPTION`, and `DEBUG_CRIT_EXCEPTION`; config alters behavior for `CONFIG_PPC_E500`, `CONFIG_PPC_E500MC`, `CONFIG_SMP`, and embedded HV/KVM cases. Integration role is foundational for `head_44x.S` and `head_85xx.S`; study risk is that many handlers depend on invisible register/stack conventions, SPRG scratch partitioning, and exact save/restore order across nested exception priorities.
