# Research: sources/bpf-next/arch/nios2/kernel/entry.S

Source group: `group-000799-3d49ea12aab2`
Grouped report: `Docs/researches/groups/group-000799-3d49ea12aab2_research.md`

## `sources/bpf-next/arch/nios2/kernel/entry.S`
Purpose: central exception, syscall, interrupt, context-switch, and kuser-helper assembly. Key pieces are exception/trap tables, `inthandler`, syscall entry/trace paths, `ret_from_exception`, IRQ dispatch, `resume`, fork return stubs, and kuser helpers `__kuser_cmpxchg`/`__kuser_sigtramp`; it depends on generated offsets, thread flags, syscall table, and trap C helpers. Integration role: lowest-level control-transfer path for the whole port; risks/study notes: syscall error encoding is arch-specific, `kuser_cmpxchg_check` rewrites interrupted user PC, and many paths rely on exact `pt_regs/switch_stack` layout.
