# Research: sources/bpftrace/src/arch/arm.cpp

Source group: `group-004687-8d07c87bf02f`
Grouped report: `Docs/researches/groups/group-004687-8d07c87bf02f_research.md`

## `sources/bpftrace/src/arch/arm.cpp`
Purpose: ARM32 and ARM64 `Arch<>` specializations. Important symbols: `__TARGET_ARCH_arm`/`arm64`, register name to `pt_regs` expression/offset maps, argument lists, return/PC/SP registers, and watchpoint mode sets. Dependencies/integration: drives `reg()`/builtin arg lowering, Clang predefines, and watchpoint validation for ARM-family targets. Risks/study notes: all offsets are kernel-ABI assumptions; ARM64 includes 32-bit compat aliases, so consumers must understand mixed userspace/kernel register naming.
