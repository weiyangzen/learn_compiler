# Research: sources/bpf-next/arch/mips/include/asm/sn/ioc3.h

Source group: `group-000784-e89c51c8c4ed`
Grouped report: `Docs/researches/groups/group-000784-e89c51c8c4ed_research.md`

## `sources/bpf-next/arch/mips/include/asm/sn/ioc3.h`
- Purpose: exhaustive IOC3 register-layout and bit-definition header for SGI SN IOC3 multifunction ASIC: serial, SuperIO, Ethernet, keyboard/mouse, GPIO, SSRAM, bytebus, and PCI config.
- Important symbols: register structs (`ioc3`, `ioc3_ethregs`, `ioc3_serialregs`, etc.), RX/TX descriptor formats, and a large set of control/status bit masks for serial DMA, Ethernet rings, GPIO, MDIO, interrupts, and SuperIO accesses.
- Integration: this is the hardware ABI for IOC3 drivers; structure packing and offset comments directly model MMIO space.
- Risks/study notes: duplicated macro names exist (`PCI_SCR_DROP_MODE_EN` appears twice) but with the same value; the struct layout assumes natural compiler packing for the shown field types, so this is a header where type-width stability matters.
