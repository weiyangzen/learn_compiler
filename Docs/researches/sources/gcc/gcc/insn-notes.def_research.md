# Research: sources/gcc/gcc/insn-notes.def

## Purpose
`insn-notes.def` is the master definition list for special RTL `NOTE` instruction kinds whose `NOTE_LINE_NUMBER` field is not an actual source line number. It is an X-macro include file: clients define `DEF_INSN_NOTE` and include this file to generate enums, tables, or other derived metadata for note kinds.

## Important APIs/data structures
- Local helper macro: `INSN_NOTE(NAME)` expands to `DEF_INSN_NOTE (NOTE_INSN_##NAME)`.
- Defined note kinds include deletion markers (`DELETED`, `DELETED_LABEL`, `DELETED_DEBUG_LABEL`), lexical block delimiters (`BLOCK_BEG`, `BLOCK_END`), function/ABI markers (`FUNCTION_BEG`, `PROLOGUE_END`, `EPILOGUE_BEG`, `UPDATE_SJLJ_CONTEXT`), exception handling markers (`EH_REGION_BEG`, `EH_REGION_END`), debug/statement markers (`VAR_LOCATION`, `BEGIN_STMT`, `INLINE_ENTRY`), CFG markers (`BASIC_BLOCK`), section switching (`SWITCH_TEXT_SECTIONS`), and DWARF frame directives (`CFI`, `CFI_LABEL`).
- The file ends by `#undef`ing `INSN_NOTE`, leaving `DEF_INSN_NOTE` under caller control.

## Control flow
- There is no runtime control flow in this file. The build-time/control-flow pattern is:
1. A consumer defines `DEF_INSN_NOTE(...)` to emit the desired artifact shape.
2. The consumer includes `insn-notes.def`.
3. Each `INSN_NOTE(...)` line invokes `DEF_INSN_NOTE` once in declaration order.
4. The helper macro is removed after expansion.
- The declaration order matters because consumers often use it to derive contiguous enum values or matching string tables.

## Dependencies
- Depends entirely on the including translation unit to define `DEF_INSN_NOTE`.
- Semantically depends on RTL note handling elsewhere in GCC, especially code interpreting `NOTE_INSN_*` values in note instructions and debug/unwind emission.

## Integration points
- Enum-generation code can include this file to define the canonical `NOTE_INSN_*` codes.
- Pretty-printers, switch statements, or metadata tables can include it with different `DEF_INSN_NOTE` definitions to stay synchronized with the canonical list.
- Comments tie individual note kinds to broader GCC subsystems such as lexical blocks, reorder blocks, exception regions, CFG bookkeeping, DWARF CFI emission, and SJLJ exception support.

## Risks
- The file explicitly warns that adding new insn-chain note kinds is strongly discouraged because GCC is removing this concept; extending it may increase technical debt in RTL note handling.
- As an X-macro source of truth, reordering or renaming entries can silently break enum/value alignment in all includers.
- Some note kinds are partially redundant with newer structures, such as `NOTE_INSN_BASIC_BLOCK`, so consumers must understand when the note is authoritative and when CFG state supersedes it.

## Test/build signals
- This file is build-time metadata rather than executable logic, so its main signal is how many independent generated artifacts depend on it.
- The deprecation comment is an important maintenance signal: changes should be justified against newer alternatives like register notes or basic-block flags.
- Successful compilation of includers is the first validation layer, because missing/renamed note codes will usually surface as enum or switch mismatches.
