# Research: sources/bpf-next/arch/s390/include/asm/entry-common.h

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/entry-common.h`
Purpose/role: s390 hooks plugged into the generic entry/exit-to-user-mode framework. Important symbols are `ARCH_EXIT_TO_USER_MODE_WORK`, `arch_enter_from_user_mode()`, `arch_exit_to_user_mode_work()`, `arch_exit_to_user_mode()`, and `arch_in_rcu_eqs()`.

Dependencies/integration: coordinates debug-ASCE checks, PAI state transitions, PER trap handling, guarded storage reload, and user FPU restore. Study note: this file is mostly policy glue; the actual heavy lifting is delegated to arch subsystems like FPU, PAI, and guarded storage.
