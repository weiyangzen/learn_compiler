# Research: sources/bpf-next/drivers/iio/dac/Makefile

Source group: `group-001941-2d735b915b71`
Grouped report: `Docs/researches/groups/group-001941-2d735b915b71_research.md`

## `sources/bpf-next/drivers/iio/dac/Makefile`
Purpose: DAC object build map. Important configuration: every `CONFIG_*` entry maps to its module, with split libraries like `ad3552r-common.o`, `ad5592r-base.o`, and `stm32-dac-core.o` built independently from front-end drivers. Integration role: reveals driver factoring and shared object reuse without reading every source file. Risks: none at runtime, but it highlights that some “core” symbols must be namespace-exported for sibling modules to link. Study notes: compare this file with `drivers/iio/dac/Kconfig` to see which entries are pure libraries versus user-selectable devices.
