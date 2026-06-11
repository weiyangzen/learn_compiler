# Research: sources/binutils-gdb/gas/frags.h

Source group: `group-000210-a907ddc3f2ae`
Grouped report: `Docs/researches/groups/group-000210-a907ddc3f2ae_research.md`

## `sources/binutils-gdb/gas/frags.h`
Purpose: frag data model and public API declarations for fragment-based output generation.

Important symbols/configuration: `struct frag` fields cover final/previous addresses, fixed and variable tail sizing (`fr_fix`, `fr_var`, `fr_offset`), relocation context (`fr_symbol`, `fr_opcode`), source location, relax state (`fr_type`, `fr_subtype`), optional CGEN/target/object-private payloads, and in-place data start `fr_literal[1]`. `SIZEOF_STRUCT_FRAG` is computed from `zero_address_frag.fr_literal`.

Dependencies/integration: relies on assembler-wide types/macros from `as.h`; shared with emitters, relaxers, listing, and target backends. Declares globals `frag_now`, `zero_address_frag`, `predefined_address_frag`.

Risks: bitfields and trailing-array layout are ABI-sensitive; `fr_literal[1]` is old-style flexible storage, so code must respect `SIZEOF_STRUCT_FRAG` rather than `sizeof(struct frag)` for allocation math.

Study notes: `frag_now->fr_fix` is explicitly invalid while building; callers should use `frag_now_fix()` or `frag_now_fix_octets()` instead.
