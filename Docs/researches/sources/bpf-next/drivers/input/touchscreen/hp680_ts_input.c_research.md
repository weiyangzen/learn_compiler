# Research: sources/bpf-next/drivers/input/touchscreen/hp680_ts_input.c

Source group: `group-002034-274bede7e9f1`
Grouped report: `Docs/researches/groups/group-002034-274bede7e9f1_research.md`

## `sources/bpf-next/drivers/input/touchscreen/hp680_ts_input.c`
- Purpose: platform-specific HP Jornada 680 touchscreen driver using SoC ADC and direct register toggling rather than a bus-attached controller.
- Important symbols: delayed-work sampling in `do_softint()`, pen IRQ handler that defers ADC reads, and hard-coded calibration ranges/IO addresses.
- Dependencies/integration: SH/HP6xx platform headers (`asm/adc.h`, `mach/hp6xx.h`), raw MMIO, global input device, and a legacy init/exit module model.
- Risks/study notes: tightly coupled to board registers and timing delays; no device model abstraction, PM, or DT; global state means only one instance.
