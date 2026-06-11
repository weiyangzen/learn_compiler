# Research: sources/binutils-gdb/sim/m4/sim_ac_option_reserved_bits.m4

Source group: `group-000626-38bda9a2505c`
Grouped report: `Docs/researches/groups/group-000626-38bda9a2505c_research.md`

## `sources/binutils-gdb/sim/m4/sim_ac_option_reserved_bits.m4`
Autoconf macro for reserved-bit checking in instructions. It accepts only `yes`/`no`, defaults to enabled unless explicitly disabled, and defines `WITH_RESERVED_BITS`. Integration role is strictness control for instruction decode/validation paths, likely in generated CGEN decoders. Risk is compatibility: enabling stricter reserved-bit checks can reject binaries that older or looser simulators tolerated. Study it when decode behavior differs across builds.
