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
