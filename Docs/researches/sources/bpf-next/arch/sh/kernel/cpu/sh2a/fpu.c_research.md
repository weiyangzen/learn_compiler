# Research: sources/bpf-next/arch/sh/kernel/cpu/sh2a/fpu.c

Source group: `group-000879-2584f21b3bdb`
Grouped report: `Docs/researches/groups/group-000879-2584f21b3bdb_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh2a/fpu.c`
SH-2A hard-FPU save/restore plus denormal-operation handling. `save_fpu()`/`restore_fpu()` move register banks explicitly, while `ieee_fpe_handler()` emulates selected denormal cases for `fcnvsd`, `fmul`, `fadd`, and `fsub` using software helpers; this is delicate correctness code with many numeric corner cases and comments noting missing guard-bit precision.
