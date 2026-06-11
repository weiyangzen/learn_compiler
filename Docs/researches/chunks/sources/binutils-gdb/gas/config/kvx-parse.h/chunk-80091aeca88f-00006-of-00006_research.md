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
