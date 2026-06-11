# Research: sources/binutils-gdb/sim/bpf/local.mk

Source group: `group-000598-ad0dd5c8976c`
Grouped report: `Docs/researches/groups/group-000598-ad0dd5c8976c_research.md`

## `sources/binutils-gdb/sim/bpf/local.mk`
- Purpose: Automake fragment wiring the BPF simulator library and `run` test binary into the build.
- Important symbols/config: builds `%D%/libsim.a` from `bpf-sim.o`, common simulator objects, generated device objects `dv-*.o`, and `sim-resume.o`; adds `%D%/run` linked with `nrun.o`.
- Dependencies/integration: pulls in shared simulator sources via `$(common_libcommon_a_SOURCES)` and `$(SIM_NEW_COMMON_OBJS)`; depends on generated `hw-config.h`.
- Risks: comment notes wildcard override to avoid incorrect reuse of `common/modules.c`; build correctness depends on generated/common object lists outside this file.
- Study notes: this shows BPF is using the generic sim infrastructure rather than a standalone executable.
