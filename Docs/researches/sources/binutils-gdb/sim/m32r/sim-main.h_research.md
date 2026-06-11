# Research: sources/binutils-gdb/sim/m32r/sim-main.h

Source group: `group-000626-38bda9a2505c`
Grouped report: `Docs/researches/groups/group-000626-38bda9a2505c_research.md`

## `sources/binutils-gdb/sim/m32r/sim-main.h`
Small integration header that ties M32R into the generic sim/CGEN framework. It forces `WITH_SCACHE_PBB 1`, includes architecture/descriptor headers (`m32r-desc.h`, `m32r-opc.h`, `cgen-sim.h`, `m32r-sim.h`), and overrides the generic memory fault path with `SIM_CORE_SIGNAL(...) -> m32r_core_signal(...)`. Its main role is ABI glue: other simulator code can include a uniform header and get the M32R-specific core-signal behavior plus the correct opcode/arch metadata. Risk is low but important: the unconditional `WITH_SCACHE_PBB` setting is global and the fault hook changes exception behavior simulator-wide for this target. Study it as the narrow seam where generic simulator code becomes M32R-aware.
