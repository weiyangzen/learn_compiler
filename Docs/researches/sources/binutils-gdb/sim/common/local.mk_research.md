# Research: sources/binutils-gdb/sim/common/local.mk

Source group: `group-000599-c707187f4bd1`
Grouped report: `Docs/researches/groups/group-000599-c707187f4bd1_research.md`

## `sources/binutils-gdb/sim/common/local.mk`
- Purpose: Automake fragment for the shared simulator sources and generated files.
- Important symbols/configuration: common flags (`AM_CPPFLAGS`, `AM_CPPFLAGS_%C%`), archive source list `%D%/libcommon.a`, generated `version.c`, generated `hw-config.h` and `modules.c`, `SIM_COMMON_HW_OBJS`, `SIM_NEW_COMMON_OBJS`, `SIM_HW_DEVICES`, and CGEN generation macros including `CGEN_GEN_MLOOP`.
- Dependencies/integration: ties the common hardware subsystem into every enabled arch build, controls which device descriptor tables are generated, and wires the CGEN pipeline and module autodetection.
- Risks/study notes: module detection is source-text based (`sed` over `sim_install_*` names), so naming conventions matter; `hw-config.h` generation is intentionally simplistic and driven by make variables; this file is the build-time map for where many of the common sources enter per-arch simulator binaries.
