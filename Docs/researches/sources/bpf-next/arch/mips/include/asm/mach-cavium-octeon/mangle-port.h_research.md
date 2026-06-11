# Research: sources/bpf-next/arch/mips/include/asm/mach-cavium-octeon/mangle-port.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-cavium-octeon/mangle-port.h`
Purpose: Octeon port-I/O swizzle policy for endian-correct MMIO and I/O space access. Key helpers are `__should_swizzle_bits`, `__should_swizzle_addr`, `__swizzle_addr_*`, and `ioswab*`; integration role is adapting generic byte/word/long accessors to Octeon boot-bus and DID-dependent wiring. Risks/study: behavior differs sharply between big- and little-endian builds.
