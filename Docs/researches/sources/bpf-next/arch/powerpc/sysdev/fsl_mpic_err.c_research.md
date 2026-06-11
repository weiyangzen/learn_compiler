# Research: sources/bpf-next/arch/powerpc/sysdev/fsl_mpic_err.c

Source group: `group-000852-435eea665e64`
Grouped report: `Docs/researches/groups/group-000852-435eea665e64_research.md`

## `sources/bpf-next/arch/powerpc/sysdev/fsl_mpic_err.c`
Adds MPIC error-interrupt support by mapping a separate error-register block, creating error HW vectors, and cascading EISR bits into the main irqdomain. The core study points are `mpic_setup_error_int()`, `mpic_map_error_int()`, and `fsl_error_int_handler()`.
