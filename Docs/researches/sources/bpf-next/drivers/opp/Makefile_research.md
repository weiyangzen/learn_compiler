# Research: sources/bpf-next/drivers/opp/Makefile

Source group: `group-002941-230897087934`
Grouped report: `Docs/researches/groups/group-002941-230897087934_research.md`

## `sources/bpf-next/drivers/opp/Makefile`
Purpose: build wiring for the OPP subsystem objects.

Important symbols/configuration:
- Always builds `core.o` and `cpu.o` into `obj-y`.
- Conditionally adds:
  - `of.o` under `CONFIG_OF`
  - `debugfs.o` under `CONFIG_DEBUG_FS`
  - `ti-opp-supply.o` under `CONFIG_ARM_TI_CPUFREQ`
- `ccflags-$(CONFIG_DEBUG_DRIVER) := -DDEBUG` enables local debug logging.

Dependencies:
- Directly reflects subsystem split: generic core, CPU helpers, DT parser, debugfs exposure, TI-specific supply helper.

Integration role:
- Shows that OF parsing and debugfs support are optional layers over the always-built OPP core.

Risks:
- `core.o` unconditionally references helpers declared in shared headers; build correctness depends on stubs or conditional implementations elsewhere.

Study notes:
- This file is the quickest way to understand subsystem composition before reading code.
