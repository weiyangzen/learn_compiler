# Research: sources/binutils-gdb/sim/igen/gen-semantics.h

Source group: `group-000617-55aa1132e5f6`
Grouped report: `Docs/researches/groups/group-000617-55aa1132e5f6_research.md`

## `sources/binutils-gdb/sim/igen/gen-semantics.h`
- Purpose: interface for semantic code generation and invalid-type classification.
- Important symbols: `print_semantic_declaration`, `print_semantic_definition`, `print_semantic_body`, `print_idecode_invalid`, and `invalid_type` with `invalid_illegal`, `invalid_fp_unavailable`, `invalid_wrong_slot`.
- Dependencies/config: references parsed instruction/opcode/cache types.
- Integration role: shared between semantic emission, icache generation, and idecode validation/error paths.
- Risks/study notes: `invalid_type` is the contract tying decode-time checks to either semantic or icache fallback handlers.
