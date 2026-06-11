# Research: sources/bpf-next/arch/sparc/include/asm/sfp-machine_32.h

Source group: `group-000886-4b1278906400`
Grouped report: `Docs/researches/groups/group-000886-4b1278906400_research.md`

## `sources/bpf-next/arch/sparc/include/asm/sfp-machine_32.h`
Purpose: sparc32 machine backend for software floating-point emulation. It defines word sizes, multiply/divide “meat” macros, NaN selection policy, multiword add/sub asm helpers, rounding/exceptions sourced from thread FSR state, and exception inhibition/trapping tests. Integration is with the generic soft-fp library and, on non-SMP, `last_task_used_math`; risk is that these macros encode both arithmetic behavior and signal/exception policy, so they are correctness-critical and hard to debug.
