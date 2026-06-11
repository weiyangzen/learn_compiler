# Research: sources/binutils-gdb/sim/erc32/sis.h

Source group: `group-000610-cf08f43f184a`
Grouped report: `Docs/researches/groups/group-000610-cf08f43f184a_research.md`

## `sources/binutils-gdb/sim/erc32/sis.h`
- Purpose: central shared header for the ERC32 simulator implementation.
- Important symbols/config: endianness macros (`HOST_{BIG,LITTLE}_ENDIAN`, `EBT`), simulator result codes, and the core state structs `pstate`, `evcell`, `estate`, and `irqcell`; declares the public cross-file API used by both frontends and the execution/device code.
- Dependencies/integration: pulls in sim callback/core headers, `sim-config.h`, `stdint.h`, and `dis-asm.h`; all ERC32 `.c` files depend on it.
- Risks: `struct pstate` mixes architectural state with timing/statistics/front-end bookkeeping, so callers must initialize it carefully; FP aliasing fields (`fs`, `fdp`, `fsi`) depend on `init_regs` setting the right pointers for host endianness.
- Study notes: `BPT_MAX`, `MAX_EVENTS`, and `FPUQN` are fixed-size design limits that shape breakpoint/event/FPU queue behavior across the whole simulator.
