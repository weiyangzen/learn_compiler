# Research: sources/binutils-gdb/sim/m4/sim_ac_option_alignment.m4

Source group: `group-000626-38bda9a2505c`
Grouped report: `Docs/researches/groups/group-000626-38bda9a2505c_research.md`

## `sources/binutils-gdb/sim/m4/sim_ac_option_alignment.m4`
Autoconf macro defining `--enable-sim-alignment`. It maps user input to `STRICT_ALIGNMENT`, `NONSTRICT_ALIGNMENT`, or `FORCED_ALIGNMENT`, then emits `WITH_ALIGNMENT` with `AC_DEFINE_UNQUOTED`. Its integration role is compile-time configuration for memory-access alignment behavior used by simulator cores. Risk is mainly configuration correctness: unsupported values hard-fail configure, and the default `0` means “accommodate all restrictions” rather than a named policy. Study it as one of the build-time knobs that directly changes memory semantics.
