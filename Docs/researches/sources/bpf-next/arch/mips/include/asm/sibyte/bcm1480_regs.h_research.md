# Research: sources/bpf-next/arch/mips/include/asm/sibyte/bcm1480_regs.h

Source group: `group-000783-9906947efe4a`
Grouped report: `Docs/researches/groups/group-000783-9906947efe4a_research.md`

## `sources/bpf-next/arch/mips/include/asm/sibyte/bcm1480_regs.h`
- Purpose: absolute physical addresses and relative offsets for BCM1480-only or BCM1480-changed blocks: memory controller, L2, PCI-X, extra MAC/DUART resources, IMR, PM, HSP, node controller, HR, and the BCM1480 physical map.
- Important symbols: `A_BCM1480_MC_BASE()/A_BCM1480_MC_REGISTER()`, BCM1480 IMR/alias mailbox builders, `A_BCM1480_PM*`, `A_BCM1480_HSP_*`, `A_BCM1480_NC_*`, and the `A_BCM1480_PHYS_*` address-map constants.
- Dependencies: layers on `sb1250_regs.h` and `sb1250_defs.h`; this is explicitly a delta header, reusing SB1250 names where blocks are compatible.
- Integration role: central address source for low-level MIPS code that maps/performs CSR reads and writes against BCM1480 peripherals.
- Risks/study notes: there are visible maintenance hazards, notably `BCM1480_IMR_ALIAS_MAILBOX_SPACING` is written as octal `0100` even though nearby addresses imply `0x100`, and `A_BCM1480_SWTRC_MATCH_TAG_MAKS_0` is misspelled while later macros reference `...MASK_0`; both deserve scrutiny before use.
