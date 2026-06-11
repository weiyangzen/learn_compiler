# Research: sources/bpf-next/arch/um/kernel/signal.c

Source group: `group-000899-f8004f860b9d`
Grouped report: `Docs/researches/groups/group-000899-f8004f860b9d_research.md`

## `sources/bpf-next/arch/um/kernel/signal.c`
Purpose: UML signal delivery and syscall-restart logic after signals. Important symbols: `handle_signal()`, `do_signal()`, trace helpers `block_signals_trace()/unblock_signals_trace()/um_trace_signals_*()`. Dependencies: generic signal machinery (`get_signal()`, `signal_setup_done()`, `restore_saved_sigmask()`), UML stack builders `setup_signal_stack_sc/si()`, ptrace single-step state, and `pt_regs` syscall helpers. Integration role: converts pending Linux signals into UML userspace signal frames and coordinates syscall restart semantics on return to userspace. Risks/study notes: restart handling is tightly coupled to UML syscall-number/return-value macros; altstack selection and `SA_RESTART` behavior are ABI-sensitive.
