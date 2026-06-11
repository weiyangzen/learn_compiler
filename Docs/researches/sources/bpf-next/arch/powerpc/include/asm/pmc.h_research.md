# Research: sources/bpf-next/arch/powerpc/include/asm/pmc.h

Source group: `group-000815-9a6350878ba7`
Grouped report: `Docs/researches/groups/group-000815-9a6350878ba7_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/pmc.h`
Purpose: interface for reserving and controlling PMC/perf interrupt hardware on PowerPC.

Important symbols/configuration: global `perf_irq` callback, reservation helpers `reserve_pmc_hardware()`/`release_pmc_hardware()`, and `ppc_enable_pmcs()`. On `CONFIG_PPC_BOOK3S_64`, `ppc_set_pmu_inuse()` updates per-CPU/per-LPAR state.

Dependencies: `pt_regs`, `lppaca`, `firmware_has_feature(FW_FEATURE_LPAR)`, and `paca` accessors.

Integration role: coordinates exclusive PMU ownership between perf and platform virtualization state, informing firmware/hypervisor-visible per-CPU bookkeeping.

Risks: `ppc_set_pmu_inuse()` has split behavior depending on LPAR and HV KVM configs; non-64-bit builds silently compile to no-op, so callers must not expect observable state everywhere.

Study notes: there are two state locations on some builds: `lppaca()->pmcregs_in_use` for pSeries LPAR visibility and `paca()->pmcregs_in_use` for HV/KVM.
