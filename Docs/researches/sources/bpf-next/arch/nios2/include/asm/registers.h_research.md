# Research: sources/bpf-next/arch/nios2/include/asm/registers.h

Source group: `group-000799-3d49ea12aab2`
Grouped report: `Docs/researches/groups/group-000799-3d49ea12aab2_research.md`

## `sources/bpf-next/arch/nios2/include/asm/registers.h`
Purpose: control-register numbers, access builtins, and register-bit definitions. Important symbols are `CTL_*`, `RDCTL/WRCTL`, `STATUS_*`, `ESTATUS_*`, and `TLBMISC_*`; it depends on runtime `cpuinfo` for `TLBMISC_PID_MASK` in C mode. Integration role: common low-level contract for IRQ, trap, TLB, and MMU code; risk: mixing compile-time and runtime-derived TLB masks means early use before `setup_cpuinfo()` would be unsafe.
