# Research: sources/binutils-gdb/sim/aarch64/local.mk

Source group: `group-000593-3054b2c1a8f8`
Grouped report: `Docs/researches/groups/group-000593-3054b2c1a8f8_research.md`

## `sources/binutils-gdb/sim/aarch64/local.mk`
Purpose: Automake fragment defining how the AArch64 simulator static library and `run` utility are built.

Important symbols/configuration:
- `nodist_%C%_libsim_a_SOURCES = %D%/modules.c` marks generated/non-distributed source.
- `%C%_libsim_a_SOURCES = $(common_libcommon_a_SOURCES)` reuses shared simulator common sources.
- `%C%_libsim_a_LIBADD` adds AArch64-specific objects: `cpustate.o`, `interp.o`, `memory.o`, `sim-resume.o`, `simulator.o`, plus generated/common hardware objects.
- `$(%C%_libsim_a_OBJECTS) $(%C%_libsim_a_LIBADD): %D%/hw-config.h` establishes a generated-header dependency.
- Overrides `%D%/modules.o: %D%/modules.c` to prevent incorrect fallback to `common/modules.c`.
- Defines `%D%/run` linked from `nrun.o`, local `libsim.a`, and `$(SIM_COMMON_LIBS)`.

Dependencies:
- Heavily coupled to higher-level `sim/Makefile.am` variables/macros such as `%C%`, `%D%`, `SIM_NEW_COMMON_OBJS`, `SIM_HW_DEVICES`, `SIM_COMMON_LIBS`.

Integration role:
- Build-system glue that turns this directory into a simulator backend and standalone runner.

Risks:
- Correctness depends on external Automake variable expansion; this file is not self-sufficient.
- The explicit modules override suggests a fragile wildcard/generation interaction in the common build system.

Study notes:
- Useful mainly to identify the compilation unit set and generated-file dependency chain.
- Confirms `modules.c` and `hw-config.h` are build-generated inputs even though their contents are not shown.
