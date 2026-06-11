# Research: sources/bpf-next/drivers/media/i2c/adv7393_regs.h

Source group: `group-002129-fccdfc6b5355`
Grouped report: `Docs/researches/groups/group-002129-fccdfc6b5355_research.md`

## `sources/bpf-next/drivers/media/i2c/adv7393_regs.h`
- Purpose: local hardware description header for ADV7393 encoder registers, bitfields, defaults, and V4L2 control ranges.
- Important symbols/configuration: defines `struct adv7393_std_info`, SD/HD register offsets, timing register `ADV7393_SD_TIMING_REG0`, FSC registers, DAC output register, and masks for pedestal, DAC output, brightness, hue, and gamma/filter options.
- Dependencies/integration: used by `adv7393.c` to build its standard/output programming and to initialize the register-shadow cache.
- Risks/study notes: many definitions are near-analogs of ADV7343 but with different defaults and naming (`PRPB` vs `PBPR`, different power values, signed control ranges), so mixing the two families mentally is an easy review trap.
