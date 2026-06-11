# Research: sources/bpf-next/arch/loongarch/include/asm/loongson.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/loongson.h`
- Purpose/keys: Loongson platform register map header covering SoC/LS7A MMIO regions, GPIO, interrupt/LPC/ACPI/RTC registers, DMA node bits, and relaxed write helpers `xconf_writel()`/`xconf_writeq()` that force completion with a following byte load.
- Deps/role: uses uncached address translation helpers and generic I/O APIs; it anchors board/chipset code such as ACPI, interrupt routing, wakeup, PCI host, and firmware interactions.
- Risks/notes: raw volatile MMIO macros bypass type safety and ordering subtleties matter; addresses are platform-specific and unsuitable outside matching Loongson chipsets.
