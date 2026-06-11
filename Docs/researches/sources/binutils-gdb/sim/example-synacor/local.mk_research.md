# Research: sources/binutils-gdb/sim/example-synacor/local.mk

Source group: `group-000610-cf08f43f184a`
Grouped report: `Docs/researches/groups/group-000610-cf08f43f184a_research.md`

## `sources/binutils-gdb/sim/example-synacor/local.mk`
- Purpose: build rules for the example Synacor simulator.
- Important symbols/config: links common simulator objects, configured device objects, and target sources (`interp.o`, `sim-main.o`, `sim-resume.o`) into `%D%/libsim.a`, plus a standalone `run` binary via `nrun.o`.
- Dependencies/integration: fully uses the generic simulator build framework rather than the older standalone SIS pattern.
- Risks: build composition is heavily driven by shared variables like `SIM_NEW_COMMON_OBJS` and `SIM_HW_DEVICES`, so target behavior depends on framework configuration outside this file.
- Study notes: unlike ERC32, there is no separate `sis` alias or readline dependency here.
