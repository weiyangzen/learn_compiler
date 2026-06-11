## `sources/binutils-gdb/gas/config/kvx-parse.h`

Partial view of a generated, data-driven parser header for the GAS KVX backend, specifically the `KV3_V1` ISA tables. The file exposes the parser entrypoints `parse(struct token_s tok)`, `free_token_list`, `setup(int version)`, and `cleanup()`, then embeds large static tables that describe the lexical classes and parse steering for one ISA version. From the visible chunk, this header is not parser logic so much as parser data: token spellings, register/modifier/immediate class metadata, and recursive-descent steering tables.

Important symbols and configuration:
- `tokens_names_kv3_v1[]` enumerates the token universe for this ISA variant: immediate classes, modifier classes, register classes, instruction mnemonics, and separators.
- Hundreds of `insn_kv3_v1_*[]` one-element string arrays map textual mnemonics like `addd`, `faddw`, `loopdo`, `tlbwrite` to token classes; separators are similarly modeled via `sep_kv3_v1_*`.
- `enum prc_kv3_v1_id_t` and `enum pmd_kv3_v1_id_t` build bitmask IDs with `_enc(...)`, encoding allowed register-class and modifier-class combinations. This is the key normalization layer between raw token spellings and parser constraints.
- `prc_kv3_v1_*[]` define actual register spellings and aliases, including packed/vectorized forms and system register aliases such as `$sp`, `$fp`, `$tp`, `$rp`, `$pc`, plus dotted/underscored synonyms like `$a0_lo` and `$a0.lo`.
- `pmd_kv3_v1_*[]` define modifier spellings such as `.eq`, `.ltu`, `.rn`, `.sat`, `.relu`, `.u`, `.@`.
- `reg_classes_kv3_v1`, `mod_classes_kv3_v1`, `imm_classes_kv3_v1`, `insn_classes_kv3_v1`, and `sep_classes_kv3_v1` assemble the raw arrays into `struct token_class` tables, then `token_classes_kv3_v1` publishes the full token-class bundle for this ISA version.
- `imm_classes_kv3_v1` uses signedness/width encoded in the integer payload (`6`, `-10`, `17`, `-54`, `32`, `64`), so the consumer must interpret sign by convention rather than type.
- `rule_kv3_v1_0000` and the following `rule_kv3_v1_xxxx[]` arrays are parse steering tables (`struct steering_rule`) with fields `steering`, `jump_target`, and `stack_it`. Visible values show normal state IDs plus sentinel-style negatives (`-1`, `-2`, `-3`) that clearly have engine-defined control meaning.

Dependencies and integration role:
- This header depends on externally defined `struct token_s`, `struct token_list`, `struct token_class`, `struct token_classes`, and `struct steering_rule`, as well as enum constants like `RegClass_kv3_v1_*`, `Modifier_kv3_v1_*`, `Instruction_kv3_v1_*`, and `Separator_kv3_v1_*`.
- The comment and prototypes place it in GAS’s KVX assembler parser path. `setup(version)` likely selects one of several ISA-version table bundles; only `KV3_V1` is visible in this chunk.
- The steering tables suggest the parser engine is generic and table-driven, with this header supplying the ISA-specific grammar and vocabulary.

Risks and maintenance concerns:
- The file is extremely large and repetitive; it is likely generated. Manual edits would be high-risk because consistency must hold across token names, enum IDs, class tables, and steering rules.
- Alias-heavy register tables increase the chance of silent divergence if one spelling is added or removed without updating related class masks.
- `imm_classes_kv3_v1` packs semantic meaning into signed integers, which is compact but brittle if consumers mishandle the convention.
- Steering tables rely on opaque numeric state IDs and sentinel values; debugging parser failures from this layer alone will be difficult.
- This chunk ends mid-table (`rule_kv3_v1_0576`), so the full parser graph and any closing aggregation structures are not visible here.

Study notes:
- Read this as generated parser metadata, not handwritten grammar code.
- Start with `token_classes_kv3_v1` to understand the lexical model, then inspect `prc_*`, `pmd_*`, and `imm_classes_*` for operand constraints.
- Treat `rule_kv3_v1_0000` as the top-level dispatch table: it appears to branch on instruction token/state IDs into deeper parse states.
- If tracing a specific mnemonic, find its `insn_kv3_v1_*` entry, then locate matching steering values in the `rule_kv3_v1_*` tables.
