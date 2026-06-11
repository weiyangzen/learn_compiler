# Research: sources/bpf-next/arch/mips/include/asm/mach-ip27/spaces.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-ip27/spaces.h`
Purpose: IP27-specific 64-bit segment bases using R10000 uncached attributes. It defines `HSPEC_BASE`, `IO_BASE`, `MSPEC_BASE`, `UNCAC_BASE`, `CAC_BASE`, `TO_MSPEC`, `TO_HSPEC`, and forces `HIGHMEM_START` to `~0UL`, integrating SGI UV-like memory access modes with the generic spaces layer. Risks/study: only meaningful on 64-bit.
