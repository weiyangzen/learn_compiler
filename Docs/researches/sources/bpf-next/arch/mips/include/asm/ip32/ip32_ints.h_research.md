# Research: sources/bpf-next/arch/mips/include/asm/ip32/ip32_ints.h

Source group: `group-000772-1c7e2ee8a077`
Grouped report: `Docs/researches/groups/group-000772-1c7e2ee8a077_research.md`

## `sources/bpf-next/arch/mips/include/asm/ip32/ip32_ints.h`
- Purpose: flat IRQ enumeration for SGI IP32, covering CRIME, MACE, MACEPCI, and MACEISA sources.
- Important symbols/config: `enum ip32_irq_no` starting after CPU IRQs, with explicit alias `CRIME_SYSCORERR_IRQ = CRIME_SOFT2_IRQ`.
- Dependencies/integration/risk: depends on `asm/irq.h` for base. Integration is IRQ-domain/static numbering for IP32 drivers. Risk is that some enum members prefixed `__` are not actual IRQs but placeholders.
