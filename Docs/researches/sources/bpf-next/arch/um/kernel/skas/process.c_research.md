# Research: sources/bpf-next/arch/um/kernel/skas/process.c

Source group: `group-000899-f8004f860b9d`
Grouped report: `Docs/researches/groups/group-000899-f8004f860b9d_research.md`

## `sources/bpf-next/arch/um/kernel/skas/process.c`
Purpose: bootstraps the main UML kernel thread, exposes current-mm helpers, and provides a lock for initial jump-buffer transitions. Important symbols: `start_uml()`, `start_kernel_proc()`, `cpu_irqstacks`, `current_stub_stack()`, `current_mm_id()`, `current_mm_sync()`, `initial_jmpbuf_lock/unlock()`. Dependencies: `start_idle_thread()`, signal-stack setup, `init_new_thread_signals()`, `um_tlb_sync()`, and init task thread fields. Integration role: connects early architecture setup in `um_arch.c` to skas runtime execution and makes current `mm`’s stub stack/id discoverable to lower-level code. Risks/study notes: `cpu_irqstacks` is global per CPU and reused across signal/IRQ contexts; null-`mm` checks matter for kernel threads.
