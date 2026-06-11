# Research: sources/bpf-next/drivers/media/pci/mantis/mantis_vp2040.c

Source group: `group-002169-b8328672e4ab`
Grouped report: `Docs/researches/groups/group-002169-b8328672e4ab_research.md`

## `sources/bpf-next/drivers/media/pci/mantis/mantis_vp2040.c`
- **Purpose/integration:** Very similar to VP-2033, but for VP-2040 / related retail variants. Provides CU1216 tuner programming, PWM EEPROM read, dual demod attach path, and exported `vp2040_config`.
- **Risks/study notes:** This file duplicates most VP-2033 logic; if behavior diverges in practice, the next step is comparing only the ID-table mapping and board-level wiring assumptions rather than the code path.
