# Research: sources/bpf-next/arch/sparc/kernel/kprobes.c

Source group: `group-000889-2b494475b17c`
Grouped report: `Docs/researches/groups/group-000889-2b494475b17c_research.md`

## `sources/bpf-next/arch/sparc/kernel/kprobes.c`
Purpose: software single-step kprobes/kretprobes implementation for sparc64, built around paired breakpoint traps because hardware single-step is unavailable. Important flow is `arch_prepare_kprobe()` storing original opcode plus `BREAKPOINT_INSTRUCTION_2`, `kprobe_handler()` switching execution to the copied instruction, `post_kprobe_handler()` restoring state, and `resume_execution()` fixing branch/return-PC side effects. Dependencies include per-CPU `current_kprobe`, `kprobe_ctlblk`, trap notifications (`DIE_DEBUG`, `DIE_DEBUG_2`), `flushw_all()`, and exception-table lookup for faults during probe handling. Integration role: hooks the arch trap path via `kprobe_trap()` and supports return probes through `__kretprobe_trampoline`. Risks/study notes: relative branches and `call`/`jmpl` need explicit fixups (`relbranch_fixup()`, `retpc_fixup()`), and nested probe reentry is handled with saved previous state rather than full handler recursion.
