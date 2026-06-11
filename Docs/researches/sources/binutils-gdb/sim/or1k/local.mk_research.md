# Research: sources/binutils-gdb/sim/or1k/local.mk

Source group: `group-000633-e43abdb75947`
Grouped report: `Docs/researches/groups/group-000633-e43abdb75947_research.md`

## `sources/binutils-gdb/sim/or1k/local.mk`
- Purpose: Automake fragment for building the OR1K simulator and regenerating CGEN-produced sources.
- Important configuration: `AM_CPPFLAGS_%C% = -DWITH_TARGET_WORD_BITSIZE=32 -DWITH_TARGET_WORD_MSB=31` fixes target word geometry. `%C%_libsim_a_LIBADD` pulls in common simulator objects plus OR1K-specific generated/runtime objects such as `decode.o`, `sem.o`, `model.o`, `mloop.o`, and CGEN support objects.
- Build/generation flow: `stamp-mloop` runs `$(CGEN_GEN_MLOOP)` on `mloop.in` with `-mono -fast -pbb -switch sem-switch.c -cpu or1k32bf`, then installs generated `eng.h`/`mloop.c` via `move-if-change`. `cgen-arch` and `cgen-cpu-decode` regenerate `arch.*`, `cpu.*`, `model.c`, `sem.c`, `sem-switch.c`, `decode.c`, and `decode.h`.
- Dependencies: depends on top-level variables/macros such as `SIM_NEW_COMMON_OBJS`, `SIM_HW_DEVICES`, `CGEN_GEN_MLOOP`, `CGEN_GEN_ARCH`, `CGEN_GEN_CPU_DECODE`, `srccom`, and `srcroot`. `hw-config.h` is an explicit prerequisite for all simulator archive objects.
- Integration role: ties the generated decoder into the final `libsim.a` and the `run` test program, and documents that this directory’s generated files come from CGEN rather than hand maintenance.
- Risks: generated artifacts are build-system-sensitive; stale generated files are possible if dependencies are incomplete. The override for `modules.o` suggests wildcard behavior elsewhere can accidentally select the wrong source, so this directory relies on careful Automake plumbing.
- Study notes: this file explains why `decode.c`/`decode.h` are marked machine-generated and where to look if instruction sets or main-loop behavior need regeneration rather than manual edits.
