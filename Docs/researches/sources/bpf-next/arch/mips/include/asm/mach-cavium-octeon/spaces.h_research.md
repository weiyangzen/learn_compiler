# Research: sources/bpf-next/arch/mips/include/asm/mach-cavium-octeon/spaces.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-cavium-octeon/spaces.h`
Purpose: Octeon-specific address-space overrides, mainly for 64-bit uncached/cached/IO bases. It sets `CAC_BASE`, `UNCAC_BASE`, and `IO_BASE` to the same high segment on 64-bit and then includes generic spaces. Risks/study: comment notes some Octeon II cores cannot handle `0xa8..`, explaining the nonstandard base choice.
