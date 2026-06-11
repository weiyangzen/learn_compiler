# Research: sources/bpf-next/drivers/input/misc/twl6040-vibra.c

Source group: `group-002024-e0afc5f2fded`
Grouped report: `Docs/researches/groups/group-002024-e0afc5f2fded_research.md`

## `sources/bpf-next/drivers/input/misc/twl6040-vibra.c`
More advanced TWL6040 vibrator driver supporting separate weak/strong motors, overcurrent IRQ handling, supply regulators, direction, and amplitude code generation. Key logic is `twl6040_vibra_code()` and `twl6040_vibra_set_effect()`, which translate requested magnitudes plus supply voltage / motor resistance properties into register values `VIBDATL/R`; enable/disable sequencing also handles an ES1.1 erratum. Dependencies are TWL6040 core APIs, platform IRQ, regulator bulk APIs, OF properties (`ti,*res`, `ti,vddvib*-uV`), and memless FF. Integration role is a richer haptics backend; study the electrical-model assumptions and the “vibra configured for audio” guard, since both affect whether requests actually take effect.
