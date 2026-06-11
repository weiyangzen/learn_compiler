# Research: sources/binutils-gdb/sim/mcore/local.mk

Source group: `group-000628-a6e1cfe9ea0d`
Grouped report: `Docs/researches/groups/group-000628-a6e1cfe9ea0d_research.md`

## `sources/binutils-gdb/sim/mcore/local.mk`
- Purpose: build rules for the MCore simulator static library and local `run` binary.
- Important symbols/configuration: library is composed from `interp.o`, common simulator objects, hardware device objects, and `sim-resume.o`; `modules.c` is generated/no-distributed.
- Dependencies/integration: standard sim build pattern, with `%D%/hw-config.h` as a prerequisite for objects and link inputs.
- Risks/study notes: no target-specific CPP overrides here, unlike m68hc11; the target depends on common sim infrastructure as-is.
