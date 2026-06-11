# Research: sources/bpf-next/arch/mips/include/asm/mach-ip30/spaces.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-ip30/spaces.h`
Purpose: IP30 address-space overrides. It sets `PHYS_OFFSET` to `0x20000000` and a 64-bit `CAC_BASE`, then includes generic spaces. Risks/study: comment explains the physical-memory offset is 512MB.
