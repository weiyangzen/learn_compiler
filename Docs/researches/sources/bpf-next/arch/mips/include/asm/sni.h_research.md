# Research: sources/bpf-next/arch/mips/include/asm/sni.h

Source group: `group-000784-e89c51c8c4ed`
Grouped report: `Docs/researches/groups/group-000784-e89c51c8c4ed_research.md`

## `sources/bpf-next/arch/mips/include/asm/sni.h`
- Purpose: platform header for Siemens Nixdorf (SNI) MIPS systems, defining board IDs, CPU IDs, ASIC PCI register addresses, IRQ assignments, IDPROM layout, and init hooks.
- Important symbols/configuration: many `PCIMT_*` MMIO addresses split by endianness, `IT_*` interrupt-pending bits, EISA/PCI interrupt numbers, IDPROM offsets, and board-specific init/irq-init prototypes.
- Integration: used by SNI platform code for board detection, ASIC programming, and IRQ routing.
- Risks/study notes: address definitions are endianness-sensitive and duplicated per mode; this header assumes fixed physical mappings and legacy hardware behavior.
