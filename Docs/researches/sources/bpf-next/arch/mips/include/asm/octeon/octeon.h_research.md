# Research: sources/bpf-next/arch/mips/include/asm/octeon/octeon.h

Source group: `group-000781-c547399cc990`
Grouped report: `Docs/researches/groups/group-000781-c547399cc990_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/octeon.h`
Purpose: Linux-facing Octeon platform umbrella with bootmem alloc APIs, boot descriptor layout, NPI helpers, IRQ/SMP hooks, CPU BIST hooks, and assorted board/platform queries. Important symbols: `struct octeon_boot_descriptor`, `union octeon_cvmemctl`, `octeon_npi_{read32,write32}`, bootmem alloc/free prototypes, and CIU3 IRQ helper declarations.

Dependencies/integration: includes `cvmx.h` and Linux `asm/bitfield.h`; bridges generic kernel code to Octeon firmware/platform services. Risks/study notes: `octeon_boot_descriptor` is explicitly ABI-coupled to assembly and bootloader layout, with endian-specific packing and flag definitions that must not drift.
