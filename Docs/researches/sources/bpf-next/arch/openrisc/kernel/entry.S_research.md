# Research: sources/bpf-next/arch/openrisc/kernel/entry.S

Source group: `group-000800-815a9778de89`
Grouped report: `Docs/researches/groups/group-000800-815a9778de89_research.md`

## `sources/bpf-next/arch/openrisc/kernel/entry.S`
- Purpose: main exception, syscall, return-to-user, and context-switch assembly path.
- Important symbols: `RESTORE_ALL`, `EXCEPTION_ENTRY`, `_sys_call_handler`, `_work_pending`, `_switch`, `ret_from_fork`, `sys_or1k_atomic`.
- Dependencies/integration: tightly coupled to `pt_regs`/`thread_info` offsets, C handlers in traps/fault/signal/time, syscall table, and trace IRQ infrastructure.
- Risks/study notes: this is the hottest and most fragile file. It intentionally saves only subsets of registers on syscall fast path, so wrappers for fork/clone save extras. Delay-slot/page-fault decoding and restart logic are nontrivial. Comments document several known compromises and historical workarounds.
