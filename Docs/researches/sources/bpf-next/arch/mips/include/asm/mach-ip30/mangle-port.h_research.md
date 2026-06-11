# Research: sources/bpf-next/arch/mips/include/asm/mach-ip30/mangle-port.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-ip30/mangle-port.h`
Purpose: IP30 port-swizzle policy. It XOR-swizzles byte/word addresses and uses standard little-endian memory conversion macros, integrating ISA/PCI I/O accesses with Octane hardware. Risks/study: nearly identical in spirit to IP27/IP32 but as a separate machine-specific contract.
