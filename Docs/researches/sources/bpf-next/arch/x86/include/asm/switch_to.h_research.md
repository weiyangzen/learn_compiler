# Research: sources/bpf-next/arch/x86/include/asm/switch_to.h

Source group: `group-000917-9fcdd6575a3e`
Grouped report: `Docs/researches/groups/group-000917-9fcdd6575a3e_research.md`

## `sources/bpf-next/arch/x86/include/asm/switch_to.h`
- Task-switch interface. Declares `__switch_to_asm()`, `__switch_to()`, fork return helpers, inactive/fork frame layouts, and small helpers for task-stack updates and kthread frame setup.
- Integration is scheduler core, fork/clone setup, and SYSENTER/Xen stack handling. Risk: `inactive_task_frame` order must match assembly exactly; `update_task_stack()` behavior differs for 32-bit, FRED, and Xen PV.
