# Research: sources/binutils-gdb/gas/config/kvx-parse.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/gas/config/kvx-parse.h`
Chunk count: 6

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/gas/config/kvx-parse.h/chunk-80091aeca88f-00001-of-00006_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/binutils-gdb/gas/config/kvx-parse.h/chunk-80091aeca88f-00002-of-00006_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/binutils-gdb/gas/config/kvx-parse.h/chunk-80091aeca88f-00003-of-00006_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/binutils-gdb/gas/config/kvx-parse.h/chunk-80091aeca88f-00004-of-00006_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/binutils-gdb/gas/config/kvx-parse.h/chunk-80091aeca88f-00005-of-00006_research.md` |
| 6 | 1310720-1557211 | `Docs/researches/chunks/sources/binutils-gdb/gas/config/kvx-parse.h/chunk-80091aeca88f-00006-of-00006_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-80091aeca88f-00001-of-00006`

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

### Chunk 2: `chunk-80091aeca88f-00002-of-00006`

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

### Chunk 3: `chunk-80091aeca88f-00003-of-00006`

## `sources/binutils-gdb/gas/config/kvx-parse.h`

This chunk is a table-heavy, `kv3_v2`-specific slice of the KVX GAS parser definition. Its visible role is to bind lexical classes and parser steering tables to one ISA revision: register/modifier/immediate/instruction/separator classes are assembled into `token_classes_kv3_v2`, then a large family of `rule_kv3_v2_xxxx` arrays encodes parser transitions for the same target.

Important visible symbols:
- `mod_classes_kv3_v2`, `imm_classes_kv3_v2`, `insn_classes_kv3_v2`, `sep_classes_kv3_v2`: `struct token_class` arrays terminated by `{ NULL, -1, -1 }`.
- `imm_classes_kv3_v2` encodes immediate forms by enum plus width/sign convention, e.g. `Immediate_kv3_v2_unsigned6`, `Immediate_kv3_v2_signed10`, `Immediate_kv3_v2_pcrel27`; negative sizes appear to mark signed forms.
- `insn_classes_kv3_v2` is the dominant payload: hundreds of mnemonics (`add*`, `fadd*`, `mul*`, `ld/st*`, cache/TLB ops, vector/x* ops, etc.) map token arrays like `insn_kv3_v2_addd` to enum IDs like `Instruction_kv3_v2_addd`, with `arr_len(...)` carrying token count.
- `token_classes_kv3_v2` aggregates all class tables for downstream parser use.
- `rule_kv3_v2_0000` onward are `struct steering_rule` arrays with fields `.steering`, `.jump_target`, `.stack_it`; `-1` is clearly an end/sentinel marker, while `-2`/`-3` are special control values used in a few rules.

Dependencies visible in the chunk:
- Data structure and macro dependencies: `struct token_class`, `struct token_classes`, `struct steering_rule`, `arr_len`.
- Symbol dependencies defined elsewhere in the file or earlier includes: token arrays (`insn_kv3_v2_*`, `pmd_kv3_v2_*`, `sep_kv3_v2_*`), enum/constants (`Instruction_kv3_v2_*`, `Immediate_kv3_v2_*`, `Separator_kv3_v2_*`).
- Integration dependency: the rule tables depend on stable numeric steering IDs; many rules cross-reference other rule numbers via `jump_target` and `stack_it`.

Integration role:
- This is effectively declarative parser data for the KVX `kv3_v2` assembler frontend.
- The token class tables define what the lexer/parser can recognize for this ISA variant.
- The steering-rule tables define how recognized tokens drive parse-state transitions, so they sit directly on the syntax-to-instruction-selection path that affects accepted assembly syntax and emitted encodings.

Risks and maintenance concerns:
- The file is extremely brittle to manual edits: enum IDs, token arrays, and rule indices must stay perfectly aligned.
- The immediate table embeds semantic width/sign data in raw integers; changing conventions would silently break validation/parsing.
- The steering tables use opaque numeric cross-links (`992`, `1706`, etc.); debugging parser behavior from this layer alone is difficult.
- The repetitive, regular structure strongly suggests generated output; hand-editing generated sections risks divergence from the source generator.
- Large static tables increase compile-time/data footprint and make review-by-diff noisy.

Study notes:
- Start from `token_classes_kv3_v2` as the entry point, then trace one mnemonic from `insn_classes_kv3_v2` into the corresponding `rule_kv3_v2_*` references.
- Treat `rule_kv3_v2_0000` as a dispatch/root table: unlike the many singleton rules, it fans out across most steering IDs.
- Pay special attention to the few nontrivial rules (`0015`, `0016`, `0019`, `0021`, `0022`, `0028`, `0030`, `0034`, `0038`, `0039`, `0789`-`0826`), since they expose actual grammar sharing/stacking behavior rather than simple terminal acceptance.
- Because this is only a partial chunk, the concrete meaning of steering IDs and special negative control values is not visible here.

### Chunk 4: `chunk-80091aeca88f-00004-of-00006`

## `sources/binutils-gdb/gas/config/kvx-parse.h`

This chunk is a generated parser-table segment for the GAS KVX backend. It finishes the `kv3_v2` parser definition and begins the `kv4_v1` token/instruction-name definitions. The visible code is data-heavy rather than algorithm-heavy: it encodes a DFA/shift-reduce-like dispatch table for architecture-specific assembly parsing.

**Purpose**
- `rule_kv3_v2_0827` through `rule_kv3_v2_1716` define many `struct steering_rule` arrays. Each entry maps a token/state combination into a `jump_target` and optional `stack_it` action, terminated by a sentinel `{ -1, -1, -1 }`.
- `rules_kv3_v2[]` aggregates every per-rule array into one indexed rule table for the `kv3_v2` parser.
- `promote_immediate_kv3_v2()` defines the immediate-widening chain for `kv3_v2`, progressively promoting token classes such as `brknumber -> unsigned6 -> signed10 -> ... -> wrapped64`.
- `setup_kv3_v2()` installs the `kv3_v2` tables into a shared parser environment `env`.
- The `kv4_v1` section starts a new architecture/version description with `tokens_names_kv4_v1[]` and a very large set of one-element instruction spelling arrays like `insn_kv4_v1_addd[] = { "addd" };`.

**Important symbols / configuration**
- `struct steering_rule`: core parse transition unit; fields visible here are `.steering`, `.jump_target`, `.stack_it`.
- `rules_kv3_v2[]`: master lookup table that makes the numbered `rule_kv3_v2_xxxx` arrays addressable by parser state.
- `promote_immediate_kv3_v2()`: the only real control logic in this chunk; promotion order is architecture-specific and likely affects operand matching precedence.
- `setup_kv3_v2()`:
  - `env.tokens_names = tokens_names_kv3_v2`
  - `env.fst_reg = RegClass_kv3_v2_aloneReg`
  - `env.sys_reg = RegClass_kv3_v2_systemReg`
  - `env.fst_mod = Modifier_kv3_v2_accesses`
  - `env.promote_immediate = promote_immediate_kv3_v2`
  - `env.rules = rules_kv3_v2`
  - `env.token_classes = &token_classes_kv3_v2`
  - `env.insns = NULL`
- `tokens_names_kv4_v1[]`: flat string table containing immediate classes, modifiers, register classes, instruction mnemonics, and punctuation tokens (`comma`, `equal`, `qmark`, brackets).
- `insn_kv4_v1_*[]`: per-mnemonic string arrays, likely referenced elsewhere by generated instruction descriptors.

**Dependencies visible in the chunk**
- Shared parser globals/types: `env`, `struct steering_rule`, `struct rule`.
- Enum namespaces not defined here but required:
  - `Immediate_kv3_v2_*`
  - `RegClass_kv3_v2_*`
  - `Modifier_kv3_v2_*`
  - `token_classes_kv3_v2`
- The `kv4_v1` section clearly depends on a similar downstream setup path, but that setup function is not visible in this chunk.

**Integration role**
- This header is not ordinary declarations; it is effectively compiled parser data for assembler front-end selection by KVX ISA version.
- `setup_kv3_v2()` is the integration hook that swaps the generic parser environment over to the `kv3_v2` token set and rule graph.
- The beginning of `kv4_v1` shows the same pattern repeating for the next ISA revision: token-name table first, then per-instruction spellings, likely followed later by rule tables and setup logic.

**Risks / maintenance concerns**
- Extremely high generated-data density: correctness depends on numeric table consistency, not readability.
- Sentinel-based termination (`-1`) is fragile if any consumer walks past bounds or if generator output is malformed.
- `rules_kv3_v2[]` must stay perfectly index-aligned with every `rule_kv3_v2_xxxx`; any omission or renumbering would silently corrupt parse behavior.
- Immediate promotion order is semantically sensitive; changing it can alter operand resolution and accepted assembly syntax.
- `env.insns = NULL` is notable: either instruction lookup is done differently for `kv3_v2`, or another stage fills it; misuse could break mnemonic resolution.
- The chunk boundary prevents confirming how `kv4_v1` consumes the visible `insn_kv4_v1_*` arrays.

**Study notes**
- Read `steering/jump_target/stack_it` as parse automaton edges plus stack actions; repeated numeric targets suggest generated LR-style or hand-rolled state-machine tables.
- The repeated clusters near rules `1688`-`1716` look like higher-level grammar entry points that branch into previously defined subrules for immediate/register variants.
- For understanding behavior, follow three layers in order:
  1. `setup_kv3_v2()` to see what the generic parser expects.
  2. `promote_immediate_kv3_v2()` to understand operand coercion.
  3. `rules_kv3_v2[]` plus selected `rule_kv3_v2_xxxx` entries to reconstruct state transitions.
- The `kv4_v1` token table mixes operand classes, registers, mnemonics, and punctuation in one enum/string space, which implies token IDs are central ABI-like parser contracts across generated tables.

### Chunk 5: `chunk-80091aeca88f-00005-of-00006`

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

### Chunk 6: `chunk-80091aeca88f-00006-of-00006`

## `sources/binutils-gdb/gas/config/kvx-parse.h`

Partial-view notes for the tail of the KVX parser table, specifically `kv4_v1`.

Purpose: this chunk is dominated by generated parser/state-machine data for KVX `kv4_v1`, plus the final backend wiring helpers. The many `rule_kv4_v1_####` arrays encode parse transitions as `struct steering_rule` entries, `rules_kv4_v1[]` aggregates them into the rule table consumed by the parser, `promote_immediate_kv4_v1()` defines immediate-token widening, and `setup_kv4_v1()` installs the KV4-v1-specific environment.

Important symbols/configuration:
- `struct steering_rule rule_kv4_v1_0625[]` through `rule_kv4_v1_1678[]`: per-state transition tables. Most end with a sentinel `{ .steering = -1, .jump_target = -1, .stack_it = -1 }`.
- `rules_kv4_v1[]`: master array of `struct rule` entries, in numeric order, each wrapping one `rule_kv4_v1_####` table.
- `promote_immediate_kv4_v1(int tok)`: promotion chain for immediates:
  `brknumber -> unsigned6 -> signed10 -> sysnumber -> signed16 -> pcrel17 -> pcrel27 -> signed27 -> wrapped8 -> signed37 -> signed43 -> wrapped32 -> signed54 -> wrapped64`.
- `setup_kv4_v1(void)`: assigns `env.tokens_names`, register-class anchors (`env.fst_reg`, `env.sys_reg`), modifier class (`env.fst_mod`), immediate promotion callback, rule table, token classes, and explicitly sets `env.insns = NULL`.

Dependencies visible here:
- Global/parser environment object `env`.
- Token/register/modifier enums and tables: `tokens_names_kv4_v1`, `RegClass_kv4_v1_aloneReg`, `RegClass_kv4_v1_systemReg`, `Modifier_kv4_v1_accesses`, `token_classes_kv4_v1`.
- Type contracts for `struct steering_rule` and `struct rule`.
- Many numeric references inside `jump_target`/`stack_it` depend on rule numbering stability across the full file.

Integration role:
- This is the backend-specific parse-control layer for GAS KVX support. The parser can select KV4-v1 behavior by calling `setup_kv4_v1()`, after which token classification, immediate promotion, and rule traversal all become architecture-version specific.
- The large rule tables appear to normalize many token alternatives onto common targets. Examples visible here include multi-entry collapse rules like `rule_kv4_v1_0790`, `0791`, `0805`, `0811`, `0948`, and higher-level dispatcher rules like `1650`-`1667`.

Risks:
- Extremely table-driven and numeric: semantics are opaque without generators or enum maps, so accidental renumbering would be catastrophic.
- Sentinel-terminated arrays rely on the parser honoring `-1` exactly; malformed generation would likely fail at runtime, not compile time.
- Repetition is very high, which strongly suggests generated code; manual edits would be error-prone and hard to review.
- `env.insns = NULL` means this setup function does not provide instruction metadata itself; if some caller assumes it is initialized here, that would be a latent integration hazard.

Study notes:
- Treat this as generated parser automaton data, not handwritten control flow.
- To understand real grammar meaning, start from the small semantic hooks here: `promote_immediate_kv4_v1()` and `setup_kv4_v1()`.
- For table reading, look for:
  `multi-entry rules` = token-set normalization,
  `stack_it` references = state stacking/chaining,
  `jump_target` references = next rule/state selection.
- Because this is the last chunk, it likely closes the KV4-v1 section and shows the final assembly of all prior rule fragments into `rules_kv4_v1[]`.
