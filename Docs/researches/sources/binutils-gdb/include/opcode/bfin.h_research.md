# Research: sources/binutils-gdb/include/opcode/bfin.h

Source group: `group-000484-99ec7bd1a03b`
Grouped report: `Docs/researches/groups/group-000484-99ec7bd1a03b_research.md`

## `sources/binutils-gdb/include/opcode/bfin.h`
- Purpose: bitfield layout definitions for Blackfin instruction formats, especially DSP32, load/store, branch, pseudo-debug, and control encodings.
- Important symbols: small semantic helpers `is_macmod_pmove`, `is_macmod_hmove`, `is_macmod_signed`; many format structs such as `DSP32Mac`, `DSP32Alu`, `LDST`, `BRCC`, `LoopSetup`; per-field `*_bits`/`*_mask` constants; `init_*` aggregate initializers.
- Dependencies/configuration: self-contained except standard C. It does not define opcode tables; instead it standardizes format descriptions used elsewhere for encode/decode.
- Integration role: consumers can describe instructions by plugging these format templates into parsers/disassemblers instead of open-coding shifts and masks. The mirrored struct definitions and `init_*` macros suggest table-driven generation or verification code.
- Risks: many nearly identical structs/macros mean copy/paste drift is a real hazard. There are naming inconsistencies such as `bits_p` vs `bits_P`, singular `bit` in some `LDSTii_*` definitions, and overlapping semantic fields whose distinction is only documented by ASCII art. Using the wrong initializer would silently misdecode.
- Study notes: the ASCII bit diagrams are the key documentation here. Read them first, then map them to `*_bits` and `*_mask`. The header is effectively a compact machine-readable ISA field map.
