# Research: sources/bpf-next/arch/hexagon/kernel/vm_switch.S

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/hexagon/kernel/vm_switch.S`
Purpose: low-level context switch. Key items: `__switch_to` saves callee-saved registers into the outgoing task’s stack frame, stores `THREADINFO_REG` and `switch_sp` into `task_struct`, loads the incoming `switch_sp`, restores callee-saved registers and `THREADINFO_REG`, then returns through restored LR. Dependencies/integration: layout depends on offsets from `asm-offsets.c` and `hexagon_switch_stack`. Risks/study: this is the other half of `copy_thread()`/`ret_from_fork`; register-save set assumes ABI/compiler conventions documented in comments.
