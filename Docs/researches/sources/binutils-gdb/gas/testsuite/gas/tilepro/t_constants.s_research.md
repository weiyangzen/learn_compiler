# Research: sources/binutils-gdb/gas/testsuite/gas/tilepro/t_constants.s

Source group: `group-000270-b4f6ca0962bf`
Grouped report: `Docs/researches/groups/group-000270-b4f6ca0962bf_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/tilepro/t_constants.s`

Purpose: TilePro GAS testsuite input that stress-tests constant parsing and data emission rather than executable behavior. `_start` is declared global in `.text`, but the file immediately switches to `.data`; the real payload is a large set of `.byte`, `.short`, `.word`, and `.int` directives using hex, decimal, negative literals, symbol arithmetic, and target-specific `lo16`/`hi16`/`ha16` forms.

Important symbols/configuration:
- `_start`: exported symbol, likely just a harness-friendly entry label.
- `label_1`, `label_2`, `label_3`: anchors for absolute values and symbol-difference expressions.
- `.align 1024`, `.align 8`, `.align 4`: verify large and smaller alignments before data emission.
- `.macro .safe_word val:vararg` emits `.word (\val) & 0xffffffff`: explicitly forces 32-bit truncation for expressions that would otherwise depend on signed overflow/range handling.
- The file mixes equivalent representations of the same idea: raw hex tables, decimal tables, signed negative tables, and arithmetic expressions, which helps validate parser normalization and emission consistency.

Dependencies:
- GNU assembler support for TilePro syntax and reloc/value-lowering operators `lo16`, `hi16`, and `ha16`.
- GAS macro expansion and expression evaluation, including parenthesized arithmetic and symbol references.
- Likely paired with expected-output files elsewhere in the testsuite, but none are visible here.

Integration role:
- Acts as backend coverage for assembler constant handling on TilePro.
- Exercises section switching, alignment padding, literal range handling for 8/16/32-bit data, and symbol-based expressions.
- The later blocks heavily probe arithmetic folding across positive and negative 32-bit boundaries, then compare plain `.word`/`.int` usage with masked `.safe_word` usage.
- Final `label_*` expressions specifically target address computation helpers and relocation-oriented constant extraction via `lo16`, `hi16`, and `ha16`.

Risks:
- Extremely brittle by design: any change in expression-folding rules, overflow diagnostics, relocation semantics, or target-specific `ha16` rounding behavior can break expected output.
- `.word` and `.int` are used interchangeably for 32-bit quantities; if a port/backend treats them differently, this file will expose it.
- `_start` has no instructions, so this is not a runnable program; treating it as one would be misleading.
- Symbol arithmetic assumptions depend on all labels staying in the same assembled data layout; edits to alignment or inserted data would cascade through many constants.

Study notes:
- Read it as a catalog of assembler edge cases, not algorithmic code.
- The sequence structure matters: first literal bytes, then 16-bit patterns, then 32-bit patterns, then decimal/signed equivalents, then increasingly complex arithmetic expressions, then label-derived values.
- The `.safe_word` introduction marks the point where the test starts caring about explicit 32-bit wraparound rather than default expression interpretation.
- The final `lo16`/`hi16`/`ha16` cases are the most target-specific part and likely the highest-value lines for understanding TilePro relocation/lowering behavior.
