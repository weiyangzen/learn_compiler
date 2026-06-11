# Research: sources/binutils-gdb/sim/microblaze/local.mk

Source group: `group-000628-a6e1cfe9ea0d`
Grouped report: `Docs/researches/groups/group-000628-a6e1cfe9ea0d_research.md`

## `sources/binutils-gdb/sim/microblaze/local.mk`
- Purpose: automake fragment for building the MicroBlaze simulator library and `run` helper.
- Important symbols/configuration: standard pattern: `interp.o` plus common simulator/device objects into `%D%/libsim.a`; generated `modules.c` remains local-only.
- Dependencies/integration: relies on common sim build machinery and generated `hw-config.h`.
- Risks/study notes: no target-specific build-time overrides are present, so architectural quirks must be handled entirely in source.
