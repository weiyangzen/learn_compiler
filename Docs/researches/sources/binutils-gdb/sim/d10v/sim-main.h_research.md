# Research: sources/binutils-gdb/sim/d10v/sim-main.h

Source group: `group-000609-88c53c13d903`
Grouped report: `Docs/researches/groups/group-000609-88c53c13d903_research.md`

## `sources/binutils-gdb/sim/d10v/sim-main.h`
Purpose: Minimal D10V target wrapper header.

Important symbols/configuration: Only includes `sim-basics.h` and `sim-base.h` and guards `SIM_MAIN_H`.

Dependencies: Purely generic simulator headers.

Integration role: Provides the target-local `sim-main.h` include expected by shared conventions, while leaving almost all D10V-specific declarations in `d10v-sim.h`.

Risks: None in isolation; the real content lives elsewhere, so readers may open this first and think the target has no private state header.

Study notes: Treat this as a compatibility shim, not the actual architecture header.
