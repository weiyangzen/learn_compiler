# Research: sources/bpf-next/arch/mips/include/asm/mach-ip27/mangle-port.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-ip27/mangle-port.h`
Purpose: IP27 port-swizzle policy. It uses XOR address adjustments for byte/word accesses and standard little-endian value mangling for memory-style transfers, integrating IO port semantics with SGI hardware byte-lane layout. Risks/study: unlike the generic header, address swizzling is always active for subword accesses.
