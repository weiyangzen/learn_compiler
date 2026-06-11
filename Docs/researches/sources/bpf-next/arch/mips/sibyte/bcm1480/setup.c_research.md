# Research: sources/bpf-next/arch/mips/sibyte/bcm1480/setup.c

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/sibyte/bcm1480/setup.c`
- Purpose: BCM1480/BCM1x80 revision decoding and platform identification.
- Key symbols: exported `soc_type`, exported `periph_rev`, exported `zbbus_mhz`, globals `sb1_pass`, `soc_pass`, `part_type`, `soc_str`, `pass_str`, `bcm1480_setup()`.
- Dependencies/integration: reads SB1 PRID plus SoC revision/config registers, decodes known parts/revisions, computes ZBbus speed from PLL-divisor fields, and prints a board summary.
- Risks/study notes: unknown revisions fall back to generic strings or trigger restart. The revision tables are explicit and incomplete by construction.
