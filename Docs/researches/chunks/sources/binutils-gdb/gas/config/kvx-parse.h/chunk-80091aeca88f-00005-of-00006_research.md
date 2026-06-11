## `sources/binutils-gdb/gas/config/kvx-parse.h`

This chunk is a generated data-heavy slice of the KVX `gas` parser for the `kv4_v1` ISA variant. Its purpose is to define the lexer/parser vocabulary and the first part of the parse automaton: instruction spellings, register/modifier/immediate token classes, separators, and `steering_rule` tables that appear to drive a table-based parser.

Important symbols and configuration:
- `insn_kv4_v1_*[]`: string tables for mnemonics, including scalar ISA ops plus many `x*` vector/matrix-style instructions such as `xmma*`, `xmove*`, `xsend*`.
- `prc_kv4_v1_id_t` and `pmd_kv4_v1_id_t`: bitmask class IDs built with `_enc(...)` over `RegClass_kv4_v1_*` and `Modifier_kv4_v1_*` enums. These encode which architectural register or modifier categories a token belongs to.
- `prc_kv4_v1_00`..`31`: register spelling tables. Visible aliases include:
  - system/control registers like `$pc`, `$ra`, `$sp`, `$tp`, `$rp`, `$s*`
  - alternate spellings for the same logical register, e.g. `$a0_lo` and `$a0.lo`
  - grouped/vectorized names such as `$a0..a15`, `$r0r1`, `$r0r1r2r3`, `$a0a1a2a3.x`
  - large `vsfr*` banks, suggesting extensive vector/system register coverage.
- `pmd_kv4_v1_00`..`28`: modifier spellings like `.r`, `.wa`, `.l1`, `.rn`, `.odd`, `.even`, `.u`, `.us`, `.@`.
- `reg_classes_kv4_v1`, `mod_classes_kv4_v1`, `imm_classes_kv4_v1`, `insn_classes_kv4_v1`, `sep_classes_kv4_v1`: token-class registries consumed through `struct token_classes token_classes_kv4_v1`.
- `rule_kv4_v1_0000` onward: `struct steering_rule` arrays. These look like DFA/LR-style transition/reduction tables keyed by `steering`, with `jump_target` and `stack_it` driving parser control flow.

Dependencies visible in the chunk:
- Types: `struct token_class`, `struct token_classes`, `struct steering_rule`.
- Enums/constants defined elsewhere in the file or included headers: `Instruction_kv4_v1_*`, `Immediate_kv4_v1_*`, `Separator_kv4_v1_*`, `RegClass_kv4_v1_*`, `Modifier_kv4_v1_*`.
- Utility macro `arr_len(...)` is used to bind string-array size to token metadata; sentinel rows use `{ NULL, -1, -1 }`.

Integration role:
- This is central parser metadata for KVX assembly acceptance in GNU `gas`.
- The lexer/tokenizer likely uses the class arrays to map raw text to token IDs and admissible categories.
- The parser then consults `rule_kv4_v1_*` to decide instruction-form transitions and reductions for `kv4_v1` syntax.

Risks and maintenance concerns:
- The file is clearly auto-generated or machine-maintained; manual edits are high-risk because array order must stay synchronized with enum values and parser expectations.
- Alias-heavy register tables can hide subtle ambiguity bugs if one alias is missing or class membership is wrong.
- The bitmask encoding assumes `RegClass_kv4_v1_aloneReg` and `Modifier_kv4_v1_accesses` are stable base values; enum drift would silently corrupt masks.
- The parser tables use magic negative values (`-1`, `-2`, `-3`) whose semantics are not visible here; debugging parser behavior from this file alone is difficult.
- The sheer volume of static tables implies nontrivial binary/data-size cost and makes review by inspection impractical.

Study notes:
- Treat this as generated parser ABI data, not hand-written logic.
- Start from `token_classes_kv4_v1` to understand lexical categories, then trace specific `Instruction_kv4_v1_*` or `RegClass_kv4_v1_*` enums elsewhere.
- For syntax issues, inspect the relevant `prc_*`/`pmd_*` table first, then the matching `rule_kv4_v1_*` entries.
- This chunk is only a partial view; the visible `rule_kv4_v1_*` sequence is incomplete, so full parser control flow cannot be reconstructed from the prompt alone.
