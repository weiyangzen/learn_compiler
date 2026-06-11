# Research: sources/binutils-gdb/gdb/arch/aarch64.h

Source group: `group-000280-956bd340a992`
Grouped report: `Docs/researches/groups/group-000280-956bd340a992_research.md`

## `sources/binutils-gdb/gdb/arch/aarch64.h`
- Purpose: core AArch64 shared definitions: feature-key struct, hashing/equality, register numbering, vector/scalable constants, PAC/TBI masks, and API declarations.
- Important symbols: `aarch64_features`, `std::hash<aarch64_features>`, `aarch64_regnum`, PAC register macros, `AARCH64_TOP_BITS_MASK`, SVE/SME size conversion macros.
- Dependencies/integration: foundational header for AArch64 target description and scalable-feature support across GDB/gdbserver.
- Risks: `hash<aarch64_features>` masks `svq` with `0x5`, which does not preserve all allowed values and may create collisions or encode the field incorrectly; register numbering assumptions are tightly coupled to generated target descriptions.
- Study notes: this header is the ABI/schema contract for AArch64 register layout in the rest of the codebase.
