## `sources/binutils-gdb/gas/config/kvx-parse.h`

This chunk is a large, table-driven slice of the KVX GAS parser configuration. It finishes the `kv3_v1` parser tables and begins `kv3_v2`. The visible code is overwhelmingly declarative: it encodes parser transitions, token vocabularies, register/modifier classes, and environment setup rather than handwritten parsing logic.

Purpose:
- `rule_kv3_v1_0577` through `rule_kv3_v1_1298` are `struct steering_rule` tables describing parse-state transitions for `kv3_v1`.
- `rules_kv3_v1[]` aggregates every per-rule array into one indexed ruleset used by the parser.
- `promote_immediate_kv3_v1()` defines immediate widening/promotion order, moving from small/strict immediates toward larger/more permissive forms.
- `setup_kv3_v1()` installs the `kv3_v1` tables into a shared global `env`.
- The `kv3_v2` section starts the next ISA variant’s token and class database: token names, instruction spellings, separator spellings, register-class encodings, register aliases, modifier-class encodings, and modifier spellings.

Important symbols/configuration:
- `struct steering_rule` entries consistently use `.steering`, `.jump_target`, and `.stack_it`; a trailing `{ -1, -1, -1 }` sentinel terminates each rule array.
- Many later `kv3_v1` rules are simple one-entry redirects, but some encode small choice sets, e.g. rules that dispatch on tokens `19/20/24/60/68/73`, or on `3/5/6/8/12/607`.
- `promote_immediate_kv3_v1()` promotion chain is:
  `unsigned6 -> signed10 -> sysnumber -> signed16 -> pcrel17 -> pcrel27 -> signed27 -> signed37 -> signed43 -> wrapped32 -> signed54 -> wrapped64`.
  This is important for operand matching precedence.
- `setup_kv3_v1()` binds:
  `env.tokens_names`, `env.fst_reg`, `env.sys_reg`, `env.fst_mod`, `env.promote_immediate`, `env.rules`, `env.token_classes`; `env.insns = NULL`.
- `tokens_names_kv3_v2[]` mixes token categories and all instruction/separator spellings into one flat token namespace.
- `insn_kv3_v2_*[]` and `sep_kv3_v2_*[]` are one-string arrays, likely normalized for a generic token-class representation.
- `prc_kv3_v2_id_t` uses `_enc(...)` bitmasks to describe compatible/aliasing register-class groups.
- `prc_kv3_v2_*[]` contain concrete textual register aliases, including alternate spellings like `$a0_lo` and `$a0.lo`, and named system-register aliases mapped to `$sNN`.
- `pmd_kv3_v2_id_t` and `pmd_kv3_v2_*[]` do the same for modifiers such as `.lt`, `.eq`, `.rn`, `.ru`, `.q`, `.d`, `.u`, `.us`, `.tn`, `.nt`, `.tt`.
- `reg_classes_kv3_v2[]` packages register alias arrays into `struct token_class` entries via `arr_len`.

Dependencies and integration role:
- Depends on types and globals not shown here: `struct steering_rule`, `struct rule`, `struct token_class`, `env`, and the token enums like `Immediate_kv3_v1_*`, `RegClass_kv3_v1_*`, `Modifier_kv3_v1_*`, `RegClass_kv3_v2_*`, `Modifier_kv3_v2_*`.
- This header is clearly consumed by a generic KVX parser/assembler frontend that switches ISA variants by calling variant setup functions and then parsing via data tables.
- The dense naming and exhaustive enumeration strongly suggest generated source; manual maintenance would be error-prone.

Risks:
- Table integrity is critical: a wrong numeric `jump_target`/`stack_it` silently changes parse behavior.
- Immediate-promotion order can affect ambiguity resolution; changing it may accept different operand forms or alter instruction selection.
- Alias duplication (`$a0_lo` and `$a0.lo`, named system registers plus `$sNN`) increases parser flexibility but raises collision/precedence risk.
- `env.insns = NULL` for `kv3_v1` is notable; if instruction metadata is expected elsewhere, this variant may rely entirely on token/rule tables.
- Because rules are index-based and cross-reference each other numerically, insertions or regenerations must stay globally consistent.

Study notes:
- Read this as generated parser data, not business logic.
- For `kv3_v1`, start with `setup_kv3_v1()`, then `promote_immediate_kv3_v1()`, then inspect high-fanout rules like `0624`, `0725`, `1132`-`1142`, and `1267`-`1298`; those show actual grammar branching patterns.
- For `kv3_v2`, the useful landmarks are `tokens_names_kv3_v2[]`, `prc_kv3_v2_id_t`/`prc_kv3_v2_*[]`, and `pmd_kv3_v2_id_t`/`pmd_kv3_v2_*[]`; they define the assembler’s accepted textual surface syntax.
- Since this is only a partial chunk, the full parser behavior also depends on earlier `kv3_v1` rules and later `kv3_v2` tables not visible here.
