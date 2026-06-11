# Research: sources/bpf-next/arch/xtensa/platforms/xt2000/include/platform/hardware.h

Source group: `group-000959-6926c6a59aea`
Grouped report: `Docs/researches/groups/group-000959-6926c6a59aea_research.md`

## `sources/bpf-next/arch/xtensa/platforms/xt2000/include/platform/hardware.h`
- Purpose: XT2000 board address/IRQ map.
- Important symbols/config: `SONIC83934_INTNUM`, `SONIC83934_ADDR`, synthetic PCI interrupt numbers `IRQ_PCI_A/B/C`, and `XT2000_LED_ADDR`.
- Dependencies: relies on Xtensa core interrupt numbering from `<asm/core.h>` and `IOADDR()` mapping.
- Integration role: consumed by XT2000 platform code/drivers to bind resources and LED MMIO.
- Risks/study notes: PCI IRQs are defined as Linux IRQ numbers above `XCHAL_NUM_INTERRUPTS`; code using them must understand the cascaded-controller convention.
