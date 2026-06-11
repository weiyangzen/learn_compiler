# Research: sources/bpf-next/drivers/block/null_blk/Makefile

Source group: `group-001066-bb99fcfbb4a4`
Grouped report: `Docs/researches/groups/group-001066-bb99fcfbb4a4_research.md`

## `sources/bpf-next/drivers/block/null_blk/Makefile`
- Purpose: build wiring for the null block driver.
- Important symbols/configuration: always builds `main.o` into `null_blk.o` when `CONFIG_BLK_DEV_NULL_BLK=y/m`; adds `trace.o` only when both zoned support and tracing are enabled; adds `zoned.o` whenever `CONFIG_BLK_DEV_ZONED` is enabled; `ccflags-y += -I$(src)` makes local trace headers available.
- Dependencies: conditional compilation ties zoned support to separate source files and tracepoints.
- Integration role: explains why `main.c` can call zoned helpers declared in `null_blk.h` and why trace code is only present for zoned builds.
- Risks: trace support is not standalone; it is coupled to zoned builds in this Makefile.
- Study notes: use this file to understand which helpers in `null_blk.h` are real vs stubbed based on config.
