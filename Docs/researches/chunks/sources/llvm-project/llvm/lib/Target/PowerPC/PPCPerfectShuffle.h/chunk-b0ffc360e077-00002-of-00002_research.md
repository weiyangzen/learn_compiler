## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCPerfectShuffle.h`

This chunk is the tail of a large PowerPC vector-shuffle lookup table. Each entry is an unsigned 32-bit encoded plan for a 4-lane shuffle pattern, with comments documenting the logical result mask, estimated cost, and chosen instruction recipe.

Important visible conventions:

- Masks use lane selectors like `<6,7,4,5>` plus `u` for an undefined/don't-care lane.
- `LHS` and `RHS` refer to the two source vectors.
- Comments name PowerPC/Altivec shuffle-building operations: `vsldoi4`, `vsldoi8`, `vsldoi12`, `vmrglw`, `vmrghw`, and splats like `vspltisw0/1/2/3`.
- Some entries are zero-cost copies, e.g. `copy LHS` and `copy RHS`.
- The table is terminated by a final `0` sentinel and closed with `};` followed by `#endif`.

The main integration role is data-driven shuffle lowering/selection: given a desired 4-lane shuffle, compiler code can index this table and recover a low-cost instruction sequence. The visible range covers many patterns involving lane values `5`, `6`, `7`, and undefined lanes, then extends into generalized `u`-prefixed patterns.

Dependencies are implicit rather than syntactic in this chunk. No includes, declarations, functions, or macros are visible here; the meaningful dependencies are on the encoder/decoder that understands the integer format and on PowerPC vector instruction semantics.

Risks and maintenance notes:

- The numeric encodings are opaque without the decoder and generator.
- The table is fragile if hand-edited: comments and encoded values can silently diverge.
- Cost changes affect emitted instruction choices, so even data-only edits can alter code generation.
- Undefined-lane entries are performance-sensitive because they enable cheaper equivalent shuffles.
- The final sentinel matters; removing or moving it could break table scanning code if consumers rely on it.

Study note: treat this as generated compiler data, not ordinary handwritten logic. The comments are the best local documentation for understanding what each encoded integer is intended to mean.
