# Research: sources/bpf-next/arch/riscv/include/asm/ftrace.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/ftrace.h`
Defines ftrace ABI and patching details for RISC-V, including the `auipc`+`jalr` call pair model, nop sizes, compat syscall filtering, and the arch-specific register snapshot layout for `CONFIG_DYNAMIC_FTRACE_WITH_ARGS`. This header is ABI/tooling-heavy: patch encodings, register save layout, and helper accessors must match assembly trampolines exactly.
