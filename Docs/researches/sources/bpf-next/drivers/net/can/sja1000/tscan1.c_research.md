# Research: sources/bpf-next/drivers/net/can/sja1000/tscan1.c

Source group: `group-002359-c46c016093a9`
Grouped report: `Docs/researches/groups/group-002359-c46c016093a9_research.md`

## `sources/bpf-next/drivers/net/can/sja1000/tscan1.c`
- Board-specific ISA driver for Technologic Systems TS-CAN1 PC104 cards: probes PLD signature/jumper state, derives IRQ from board jumpers, picks the first free working SJA1000 I/O window from a fixed table, enables the PLD mapping, and then reuses the generic SJA1000 registration path.
- Risks/study notes: board discovery is hardware-signature based and only supports four JP1/JP2 board slots; successful SJA1000 registration is also used as the functional probe for chosen I/O address; cleanup must disable PLD-mapped SJA1000 space before releasing regions.
