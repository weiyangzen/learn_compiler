# Research: sources/binutils-gdb/sim/moxie/sim-main.h

Source group: `group-000630-da1df6b97510`
Grouped report: `Docs/researches/groups/group-000630-da1df6b97510_research.md`

## `sources/binutils-gdb/sim/moxie/sim-main.h`
- Purpose: minimal Moxie simulator umbrella header.
- Important symbols/config: only includes `sim-basics.h` and `sim-base.h`.
- Dependencies: generic simulator framework only.
- Integration role: establishes the baseline include surface for Moxie sources; there are no target-specific hooks/macros here.
- Risks: none visible beyond being intentionally sparse.
- Study notes: contrast with MN10300 `sim-main.h`; Moxie does not use generated code hook injection here.
