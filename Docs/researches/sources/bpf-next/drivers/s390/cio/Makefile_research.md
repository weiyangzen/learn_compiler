# Research: sources/bpf-next/drivers/s390/cio/Makefile

Source group: `group-003155-d530593f24c0`
Grouped report: `Docs/researches/groups/group-003155-d530593f24c0_research.md`

## `sources/bpf-next/drivers/s390/cio/Makefile`
- Purpose: build composition for the s390 common-I/O subsystem and optional subcomponents.
- Important symbols/config: always-built core objects (`cio.o`, `css.o`, `ccw_device.o`, `trace.o`, etc.), grouped object lists for `qdio` and `vfio_ccw`, and config gates like `CONFIG_CHSC_SCH`, `CONFIG_QDIO`, `CONFIG_CCWGROUP`.
- Dependencies/integration/risks/study notes: `CFLAGS_trace.o` and `CFLAGS_vfio_ccw_trace.o` add `-I$(src)` so trace includes resolve; useful as a subsystem map before reading individual `cio` files.
