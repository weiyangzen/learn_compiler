# Research: sources/bpf-next/arch/arm/nwfpe/Makefile

Source group: `group-000716-20c478bf1d28`
Grouped report: `Docs/researches/groups/group-000716-20c478bf1d28_research.md`

## `sources/bpf-next/arch/arm/nwfpe/Makefile`
Purpose: build rules for the NetWinder floating-point emulator. Important symbols/configuration: `nwfpe-y` object list, optional `extended_cpdo.o` under `CONFIG_FPE_NWFPE_XP`, and a Clang-specific `CFLAGS_softfloat.o += -mllvm -replexitval=never` workaround to avoid generating `__aeabi_uldivmod()` in `float64_rem()`. Dependencies/integration: produces `nwfpe.o` when `CONFIG_FPE_NWFPE` is enabled. Risks/study notes: the Clang flag is narrowly targeted and signals codegen sensitivity in the SoftFloat build.
