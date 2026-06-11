# Research: sources/bpf-next/include/linux/mfd/syscon/atmel-smc.h

Source group: `group-003780-4aef389a097d`
Grouped report: `Docs/researches/groups/group-003780-4aef389a097d_research.md`

## `sources/bpf-next/include/linux/mfd/syscon/atmel-smc.h`
Higher-level Atmel SMC/HSMC timing/configuration API with register offset macros, mode/timing bitfields, `struct atmel_smc_cs_conf`, and helpers to build/apply/read chip-select timing configs through regmap. Integration role is strong: NAND/SMC consumers use this as a structured timing programming interface rather than open-coding register words. Risk is timing-unit interpretation; callers must pass cycle counts that already reflect clock timing calculations.
