# Research: sources/binutils-gdb/sim/m4/sim_ac_option_stdio.m4

Source group: `group-000626-38bda9a2505c`
Grouped report: `Docs/researches/groups/group-000626-38bda9a2505c_research.md`

## `sources/binutils-gdb/sim/m4/sim_ac_option_stdio.m4`
Autoconf macro deciding how simulated console I/O is routed. It maps `--enable-sim-stdio` to `DO_USE_STDIO` or `DONT_USE_STDIO`, defines `WITH_STDIO`, and defaults to `0` unless set. Integration role is host I/O plumbing for target program input/output. Risk is user-visible behavior differences around buffering and console interaction rather than ISA correctness. Study it when simulator I/O feels inconsistent across builds.
