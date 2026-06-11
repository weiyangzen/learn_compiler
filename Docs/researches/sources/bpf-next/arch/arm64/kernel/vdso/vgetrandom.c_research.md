# Research: sources/bpf-next/arch/arm64/kernel/vdso/vgetrandom.c

Source group: `group-000734-2c13c506509f`
Grouped report: `Docs/researches/groups/group-000734-2c13c506509f_research.md`

## `sources/bpf-next/arch/arm64/kernel/vdso/vgetrandom.c`
Purpose: arm64 vDSO `getrandom` entry point. `__kernel_getrandom()` uses the common `__cvdso_getrandom()` helper when `ARM64_HAS_FPSIMD` alternatives say the fast path is available; otherwise it supports a sentinel probe (`opaque_len == ~0UL && !buffer && !len && !flags`) that returns `-ENOSYS`, then falls back to the syscall wrapper. Dependencies are the alternative mechanism and common vDSO getrandom support. Risk: the sentinel probe is non-obvious API behavior, and the fast path is gated purely on visible FPSIMD capability.
