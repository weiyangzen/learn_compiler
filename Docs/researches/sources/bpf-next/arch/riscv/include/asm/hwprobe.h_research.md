# Research: sources/bpf-next/arch/riscv/include/asm/hwprobe.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/hwprobe.h`
Adds helpers for validating hwprobe keys, identifying bitmask-style keys, comparing probe pairs, and MMU-gated async probe lifecycle hooks. Integration is with the userspace hwprobe syscall ABI; the risk is key/value semantics changing without synchronized userspace expectations.
