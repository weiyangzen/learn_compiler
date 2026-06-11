# Research: sources/bpf-next/arch/powerpc/perf/Makefile

Source group: `group-000838-a729f764ad4e`
Grouped report: `Docs/researches/groups/group-000838-a729f764ad4e_research.md`

## `sources/bpf-next/arch/powerpc/perf/Makefile`
Purpose: build selection for the PowerPC perf subsystem.

Important symbols/configuration: common objects are always included (`callchain.o`, arch-width `callchain_$(BITS).o`, `perf_regs.o`); `CONFIG_PPC_PERF_CTRS` selects Book3S PMU core plus width-specific PMU backends; `CONFIG_FSL_EMB_PERF_EVENT*`, `CONFIG_HV_PERF_CTRS`, `CONFIG_VPA_PMU`, `CONFIG_KVM_BOOK3S_HV_PMU`, and `CONFIG_PPC_8xx` gate other PMU families; `obj64-y`/`obj32-y` are folded into `obj-$(CONFIG_PPC64/PPC32)`.

Dependencies/integration: this is the topology map tying generic perf infrastructure to CPU-family-specific drivers and assembly helpers like `bhrb.o`.

Risks: configuration-driven object selection means missing Kconfig combinations can silently omit PMU support; width split matters because several implementations assume 32-bit or 64-bit SPR/MMCR semantics.

Study notes: use this file first to understand which PMU sources are mutually exclusive, shared, or architecture-width-specific.
