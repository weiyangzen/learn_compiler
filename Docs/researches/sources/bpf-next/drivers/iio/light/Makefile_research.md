# Research: sources/bpf-next/drivers/iio/light/Makefile

Source group: `group-001952-38da0ee56b81`
Grouped report: `Docs/researches/groups/group-001952-38da0ee56b81_research.md`

## `sources/bpf-next/drivers/iio/light/Makefile`
- Purpose: maps `CONFIG_*` symbols from `Kconfig` to the concrete object files built in `drivers/iio/light/`.
- Important symbols/config: one `obj-$(CONFIG_...) += ...` per driver; `ST_UVIS25` is split into `st_uvis25_core.o` plus transport objects, and naming usually follows the module names documented in `Kconfig`.
- Integration/risk notes: this is the link-time view of the light-sensor subtree. The alphabetical ordering comment matters for maintainability; mismatches between `Kconfig` symbols and object names would surface here first.
