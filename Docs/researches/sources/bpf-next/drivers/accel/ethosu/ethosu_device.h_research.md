# Research: sources/bpf-next/drivers/accel/ethosu/ethosu_device.h

Source group: `group-000977-057a1d9d1ad2`
Grouped report: `Docs/researches/groups/group-000977-057a1d9d1ad2_research.md`

## `sources/bpf-next/drivers/accel/ethosu/ethosu_device.h`
- Purpose: Ethos-U hardware register definitions, command opcode enum, and main `ethosu_device` structure.
- Key symbols/config: NPU register offsets, ID/config/status bitfields, large `enum ethosu_cmds`, `ETHOSU_SRAM_REGION`, `ethosu_device`, and `ethosu_is_u65()`.
- Dependencies/integration: shared by Ethos-U driver, GEM validation, and job submission code.
- Risks/study notes: command enum mixes U65/U85-only values; region semantics matter because validated cmdstreams compute per-region size and output-write sets from these opcodes.
