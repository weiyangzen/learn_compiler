# Research: sources/binutils-gdb/sim/m4/sim_ac_option_endian.m4

Source group: `group-000626-38bda9a2505c`
Grouped report: `Docs/researches/groups/group-000626-38bda9a2505c_research.md`

## `sources/binutils-gdb/sim/m4/sim_ac_option_endian.m4`
Autoconf macro for target byte order selection via `--enable-sim-endian`. It maps big/little requests to `BFD_ENDIAN_BIG` or `BFD_ENDIAN_LITTLE`, otherwise leaves `BFD_ENDIAN_UNKNOWN`, and defines `WITH_TARGET_BYTE_ORDER`. Integration role is compile-time target-endian control for simulators that can vary endianness. Notable risk: the final `AC_MSG_RESULT` prints `${sim_alignment:-no}` instead of the endian variable, which looks like a copy-paste bug in configure output even if the define is correct. Study it because endian mismatches are catastrophic and the status message is unreliable.
