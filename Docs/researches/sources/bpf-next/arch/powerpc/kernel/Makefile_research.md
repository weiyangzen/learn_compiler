# Research: sources/bpf-next/arch/powerpc/kernel/Makefile

Source group: `group-000817-97be437de666`
Grouped report: `Docs/researches/groups/group-000817-97be437de666_research.md`

## `sources/bpf-next/arch/powerpc/kernel/Makefile`
Purpose: build script for `arch/powerpc/kernel`, selecting objects by config, tuning compiler flags for early boot/sensitive code, and disabling tracing/sanitizers where unsafe. Dependencies/integration: heavily driven by `CONFIG_PPC32/64`, early boot, KASAN/KCSAN/KCOV/UBSAN, kprobes, VDSO wrappers, relocatable kernels, RTAS/KVM/XIVE/etc.; risk/study note: this file shows which objects are considered translation-off or instrumentation-hostile (`prom_init`, `cputable`, `btext`, `setup_64`, `paca`, `traps` on PPC64), making it a useful map of sensitive execution paths.
