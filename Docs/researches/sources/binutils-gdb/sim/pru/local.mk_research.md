# Research: sources/binutils-gdb/sim/pru/local.mk

Source group: `group-000641-0dd236f04554`
Grouped report: `Docs/researches/groups/group-000641-0dd236f04554_research.md`

## `sources/binutils-gdb/sim/pru/local.mk`
- Purpose: Automake fragment for building the PRU simulator library and standalone runner.
- Important symbols/config: `%C%_libsim_a_LIBADD` pulls in common sim objects plus `interp.o` and `sim-resume.o`; `noinst_PROGRAMS += %D%/run`; generated `modules.c` override prevents accidental use of `common/modules.c`.
- Dependencies/integration: depends on top-level sim make variables such as `SIM_NEW_COMMON_OBJS`, `SIM_HW_DEVICES`, `SIM_COMMON_LIBS`, and generated `hw-config.h`.
- Risks/study notes: no explicit per-target CPP flags here; architecture behavior is mostly driven by shared sim infrastructure plus `interp.c`.
