# Research: sources/binutils-gdb/sim/ft32/local.mk

Source group: `group-000616-24de944a634b`
Grouped report: `Docs/researches/groups/group-000616-24de944a634b_research.md`

## `sources/binutils-gdb/sim/ft32/local.mk`
- Purpose: Automake fragment for building the FT32 simulator library and standalone runner.
- Important symbols/config: `%C%_libsim_a_LIBADD` links common sim objects, hardware-device stubs, `interp.o`, and `sim-resume.o`; `nodist_%C%_libsim_a_SOURCES` uses generated `modules.c`; standalone `run` links `nrun.o`, `libsim.a`, and common sim libs.
- Dependencies: relies on top-level sim make variables such as `SIM_NEW_COMMON_OBJS`, `SIM_HW_DEVICES`, `SIM_COMMON_LIBS`, and generated `hw-config.h`.
- Integration role: selects the FT32 interpreter implementation as the target-specific execution engine inside the generic sim build.
- Risks: build behavior depends heavily on inherited make variables; overriding `modules.o` is necessary to avoid incorrect wildcard pickup from `common/modules.c`.
- Study notes: compare with other targets’ `local.mk` files to see the standard simulator packaging pattern.
