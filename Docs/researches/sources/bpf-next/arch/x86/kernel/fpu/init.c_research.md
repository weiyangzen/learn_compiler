# Research: sources/bpf-next/arch/x86/kernel/fpu/init.c

Source group: `group-000928-e4c6973b5936`
Grouped report: `Docs/researches/groups/group-000928-e4c6973b5936_research.md`

## `sources/bpf-next/arch/x86/kernel/fpu/init.c`
Handles boot-time FPU feature probing, control-register setup, xstate sizing bootstrap, and task-struct sizing. Key routines are `fpu__init_cpu_generic()`, `fpu__init_cpu()`, `fpu__probe_without_cpuid()`, `fpu__init_system_mxcsr()`, `fpu__init_system_xstate_size_legacy()`, and `fpu__init_system()`. Dependencies include CR0/CR4 manipulation, boot CPU feature bits, `fpstate_init_user()`, xstate-specific init in unseen code, and the global `arch_task_struct_size`. Integration role is one-time system bring-up for all later FPU paths; risks are early-boot ordering requirements and legacy no-CPUID/no-FPU fallback behavior, including halting if no hardware FPU and no math emulation exist. Study note: task size is dynamically adjusted because `struct fpu` lives after `task_struct` and embeds variable-sized fpstate.
