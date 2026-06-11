# Research: sources/bpf-next/drivers/media/dvb-frontends/Makefile

Source group: `group-002106-f2788ee1dbd3`
Grouped report: `Docs/researches/groups/group-002106-f2788ee1dbd3_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/Makefile`
- Purpose: maps `CONFIG_DVB_*` symbols to built objects/subdirectories for the DVB frontend driver set.
- Important symbols: composite modules use `*-objs` (`cxd2820r`, `drxd`, `drxk`, `stb0899`, `stv0900`); everything else is mostly one-object-per-config.
- Dependency/build details: global `ccflags-y` adds tuner include path; `CONFIG_DVB_RTL2832_SDR` conditionally adds USB frontend headers because that driver reaches into USB PM internals.
- Integration role: direct build counterpart to Kconfig. The “alphabetically sorted by Kconfig name” comment is maintenance-critical for diffs/review.
- Risks: non-obvious cross-directory coupling via include paths and subdir objects (`cxd2880/`, `drx39xyj/`) can hide ABI/build breakage if symbols move.
- Study notes: use this file to confirm exact object names and whether a Kconfig symbol yields a monolithic object, multi-object module, or subdirectory build.
