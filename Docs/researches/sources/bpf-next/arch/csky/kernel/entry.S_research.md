# Research: sources/bpf-next/arch/csky/kernel/entry.S

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/kernel/entry.S`
Core exception/syscall/IRQ entry and context-switch assembly. It handles full register save/restore, context tracking, syscall dispatch and tracing, exception return work masks, TLS trap handling, and `__switch_to`; it depends heavily on `asm-offsets.h`, `thread_info` flags, ABI register conventions, and helper C functions like `do_page_fault`, `syscall_trace_*`, `do_notify_resume`, and `generic_handle_arch_irq`. This is the architectural control-flow spine; risks are high because signal delivery, preemption, tracing, and ABI-v1/v2 argument marshaling all converge here.
