# Research: sources/binutils-gdb/sim/h8300/local.mk

Source group: `group-000616-24de944a634b`
Grouped report: `Docs/researches/groups/group-000616-24de944a634b_research.md`

## `sources/binutils-gdb/sim/h8300/local.mk`
- Purpose: Automake fragment for the H8/300 simulator.
- Important symbols/config: packages `compile.o` as the target-specific interpreter, links common sim objects and `sim-resume.o`, generates `libsim.a`, and builds standalone `run`.
- Dependencies: same shared sim build variables/patterns as FT32.
- Integration role: declares H8/300’s interpreter-based simulator as a noinst library and standalone runner within the sim build.
- Risks: same wildcard/module-generation caveat as other targets; `modules.o` override prevents accidental use of the common generated module source.
- Study notes: nearly identical to FT32’s build fragment except for the target object list, which highlights how standardized the per-target packaging is.
