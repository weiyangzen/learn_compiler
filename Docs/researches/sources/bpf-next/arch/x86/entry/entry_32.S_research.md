# Research: sources/bpf-next/arch/x86/entry/entry_32.S

Source group: `group-000905-4530d34072be`
Grouped report: `Docs/researches/groups/group-000905-4530d34072be_research.md`

## `sources/bpf-next/arch/x86/entry/entry_32.S`
Purpose: main 32-bit x86 entry/exception/syscall assembly, including INT80, SYSENTER, NMI, exception dispatch, stack switching, PTI handling, and context-switch assembly.

Important symbols/configuration: major entry points include `entry_SYSENTER_32`, `entry_INT80_32`, `asm_exc_nmi`, `asm_exc_double_fault`, `__switch_to_asm`, and `ret_from_fork_asm`. The file defines extensive macros for CR3 switching, frame fixups, save/restore sequences, ESPFIX handling, kernel-entry-stack to task-stack migration, exception stub generation, and paranoid exit paths. `handle_exception` is the central common exception path.

Dependencies/integration: depends heavily on [calling.h], per-CPU/TSS layout, alternative patching, PTI configuration, and kernel C handlers such as `do_SYSENTER_32`, `do_int80_syscall_32`, `exc_nmi`, `doublefault_shim`, `__switch_to`, and `ret_from_fork`.

Risks/study notes: this is the highest-risk file in the subset: control-flow, privilege transitions, CR3 state, stack selection, and mitigation ordering all interact. The comments are unusually rich and are part of the implementation contract; for study, track one path at a time: SYSENTER fastpath, INT80 return path, NMI on entry stack, and kernel-stack/entry-stack switching.
