# Research: sources/bpf-next/arch/powerpc/include/asm/reg_fsl_emb.h

Source group: `group-000816-01d56537312d`
Grouped report: `Docs/researches/groups/group-000816-01d56537312d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/reg_fsl_emb.h`
- Freescale embedded performance-monitor extension. It adds inline asm accessors for PMR registers and defines the PMR number and control-bit namespace.
- Important symbols are `mfpmr()`/`mtpmr()`, counter/control registers `PMRN_PMC*`, `PMRN_PMLCA*`, `PMRN_PMLCB*`, `PMRN_PMGC0`, and their user-accessible counterparts `PMRN_UPMC*`/`UPMLCA*`/`UPMLCB*`.
- It is only enabled under `CONFIG_FSL_EMB_PERFMON` and then included from `reg.h`, so perf/PMU code can use a unified register header.
- Risks/study notes: the asm hard-codes `.machine e300`, so it is tightly coupled to assembler support and Freescale cores; `mtpmr()` uses inline asm constraints that should be read carefully because misuse here affects codegen directly.
