# Research: sources/bpf-next/arch/mips/include/asm/mach-ip32/mangle-port.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-ip32/mangle-port.h`
Purpose: IP32 I/O swizzle policy. It XOR-swizzles subword addresses and uses standard `cpu_to_le*` memory conversion helpers, integrating port I/O with O2 bus byte-lane behavior. Risks/study: same conceptual contract as other SGI machine headers.
