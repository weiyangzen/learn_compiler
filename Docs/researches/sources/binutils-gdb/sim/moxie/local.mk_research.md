# Research: sources/binutils-gdb/sim/moxie/local.mk

Source group: `group-000630-da1df6b97510`
Grouped report: `Docs/researches/groups/group-000630-da1df6b97510_research.md`

## `sources/binutils-gdb/sim/moxie/local.mk`
- Purpose: Automake fragment for the Moxie simulator and its bundled DTB asset.
- Important symbols/config: `AM_CPPFLAGS_%C%` bakes in `DTB="$(dtbdir)/moxie-gdb.dtb"`; `dtbdir = $(datadir)/gdb/dtb`; `dtb_DATA` installs the blob; the `moxie-gdb.dtb` rule rebuilds from DTS when `dtc` is available.
- Dependencies: common sim objects, `interp.o`, `sim-resume.o`, and external `dtc` for maintaining the blob.
- Integration role: couples the runtime’s `load_dtb` path with installed build artifacts.
- Risks: if `dtc` is absent, the source-tree DTB may stay stale; runtime behavior depends on the installed blob path matching the compile-time macro.
- Study notes: this file is the only visible evidence of how the Moxie simulator expects a device tree to enter the runtime.
