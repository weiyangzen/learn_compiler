# Research: sources/bpf-next/arch/mips/include/asm/mach-ip22/spaces.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-ip22/spaces.h`
Purpose: IP22 physical memory offset override. It sets `PHYS_OFFSET` to `0x08000000` before pulling in generic spaces, integrating SGI IP22’s RAM placement with the kernel memory map. Risks/study: otherwise fully inherited behavior.
