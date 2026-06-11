# Research: sources/babeltrace/tests/plugins/flt.lttng-utils.debug-info/bins/Makefile

Source group: `group-000041-a8e54896d806`
Grouped report: `Docs/researches/groups/group-000041-a8e54896d806_research.md`

## `sources/babeltrace/tests/plugins/flt.lttng-utils.debug-info/bins/Makefile`
- Purpose/key symbols: Produces four binary-layout variants of `libhello-so`: full DWARF, stripped ELF-only, split DWARF by build ID, and split DWARF by GNU debug link. `BUILD_ID_*`, `OBJS`, and the `objcopy` rules are the important configuration.
- Dependencies/integration: Requires a compiler, `objcopy`, `lttng-ust`, and the local source objects `tp.o`/`libhello.o`. Output layout is consumed by the debug-info and DWARF tests.
- Risks/study notes: This file defines the artifact semantics the tests assume, including fixed build ID bytes and debug-prefix remapping. The debug-link recipe mutates temporary files in place, so command correctness matters for reproducibility.
