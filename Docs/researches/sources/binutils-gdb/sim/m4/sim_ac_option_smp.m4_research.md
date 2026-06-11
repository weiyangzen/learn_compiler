# Research: sources/binutils-gdb/sim/m4/sim_ac_option_smp.m4

Source group: `group-000626-38bda9a2505c`
Grouped report: `Docs/researches/groups/group-000626-38bda9a2505c_research.md`

## `sources/binutils-gdb/sim/m4/sim_ac_option_smp.m4`
Autoconf macro for simulator CPU-count configuration. It parses `--enable-sim-smp`, exports `IGEN_FLAGS_SMP`, and only defines `WITH_SMP` when the requested value is nonzero. Integration role is code-generation/build support for multiprocessor-capable simulators, even though the default remains effectively single-core. Risk is partly historical: comments note inconsistent behavior across targets and a deferred cleanup, so SMP support may be uneven. Study it as a build-level multiplicity control rather than a guarantee of runtime SMP correctness.
