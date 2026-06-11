# Research: sources/bpf-next/arch/powerpc/include/asm/fsl_pamu_stash.h

Source group: `group-000812-1943efdbb649`
Grouped report: `Docs/researches/groups/group-000812-1943efdbb649_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/fsl_pamu_stash.h`
- Purpose: declaration surface for Freescale PAMU cache-stash configuration.
- Important symbols: `enum pamu_stash_target` (`L1/L2/L3`) and `fsl_pamu_configure_l1_stash(struct iommu_domain *, u32 cpu)`.
- Dependencies/integration: integrates with IOMMU domains; only L1 stash configuration is declared here despite broader stash target enum.
- Risks/study notes: small API header; actual semantics of per-CPU stash selection are elsewhere.
