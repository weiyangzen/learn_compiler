# Research: sources/bpf-next/arch/m68k/include/asm/bvme6000hw.h

Source group: `group-000759-0360fa175d3a`
Grouped report: `Docs/researches/groups/group-000759-0360fa175d3a_research.md`

## `sources/bpf-next/arch/m68k/include/asm/bvme6000hw.h`
- Hardware register/address definitions for the BVME6000 platform: PIT/RTC layouts, Ethernet/SCSI/SCC/RTC interrupt numbers, config-switch bits, and address-control registers.
- Integration role is board-specific driver/platform code. The padded MMIO structs are clearly designed to match sparse byte-lane hardware layout, so any consumer should avoid taking liberties with packing assumptions.
