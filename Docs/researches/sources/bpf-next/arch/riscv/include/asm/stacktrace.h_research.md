# Research: sources/bpf-next/arch/riscv/include/asm/stacktrace.h

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/include/asm/stacktrace.h`
Stack walking/backtrace interface. It defines `stackframe { fp, ra }`, declares `walk_stackframe()`/`dump_backtrace()`, provides `on_thread_stack()`, and declares per-CPU overflow stacks for `CONFIG_VMAP_STACK`. Integration role is unwind/debug code; study point is frame-pointer oriented unwinding.
