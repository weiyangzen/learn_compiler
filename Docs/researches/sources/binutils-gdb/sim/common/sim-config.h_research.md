# Research: sources/binutils-gdb/sim/common/sim-config.h

Source group: `group-000600-fbec077559ec`
Grouped report: `Docs/researches/groups/group-000600-fbec077559ec_research.md`

## `sources/binutils-gdb/sim/common/sim-config.h`
- Purpose: compile-time/runtime configuration contract for host endianness, target word sizes, environment modes, alignment behavior, stdio, SMP, and optional floating-point policy.
- Important symbols: `HOST_BYTE_ORDER`, `CURRENT_TARGET_BYTE_ORDER`, `WITH_XOR_ENDIAN`, `MAX_NR_PROCESSORS`, `WITH_TARGET_*BITSIZE`, `WITH_TARGET_WORD_MSB`, `enum sim_environment`, `enum sim_alignments`, and `CURRENT_*` macros.
- Dependencies/integration: consumed broadly across the simulator framework; explicitly rejects `SIM_COMMON_BUILD`.
- Risks: many defaults silently choose workable values (`32`-bit word, `MSB=0`, nonstrict alignment), so a port can build with unintended assumptions; `CURRENT_*` mixes compile-time and mutable global runtime state.
- Study notes: this header is where target modeling policy becomes preprocessor-visible, so it shapes code generation in `sim-bits`, `sim-endian`, `sim-core`, and other modules.
