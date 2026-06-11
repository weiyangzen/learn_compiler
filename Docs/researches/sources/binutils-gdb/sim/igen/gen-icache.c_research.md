# Research: sources/binutils-gdb/sim/igen/gen-icache.c

Source group: `group-000616-24de944a634b`
Grouped report: `Docs/researches/groups/group-000616-24de944a634b_research.md`

## `sources/binutils-gdb/sim/igen/gen-icache.c`
- Purpose: emits instruction-cache data structures and helper functions for IGEN-generated simulators, including field extraction and optional semantic execution on icache fill.
- Important symbols/config: `print_icache_extraction` is the core policy function deciding whether a value is a `scratch_value`, `compute_value`, or `cache_value`, and whether it becomes a local declaration, macro define, or cache member access. `print_icache_body` emits extraction/fill logic. `print_icache_struct` builds the per-format `union crack` layout inside the cache entry type.
- Dependencies: same generator stack as `gen-engine.c`, especially filter-set utilities, instruction/field metadata, cache rules, and global `options` (`gen.icache`, `gen.direct_access`, `gen.semantic_icache`, `gen.insn_in_icache`).
- Integration role: this is the bridge between static instruction metadata and runtime icache layout. It determines what decoded fields are cached, recomputed, or exposed as direct macros, and it emits the decode-to-icache functions used by generated engines.
- Risks: highly coupled to naming conventions and filter-set matching. Constant-field optimization paths are subtle, especially for boolean opcode bits and expanded instructions. Direct-access mode relies on temporary `#define`/`#undef` emission, which is powerful but fragile.
- Study notes: start with `print_icache_struct`, then `print_icache_body`, then `print_icache_function`. The distinction between `cache_rules` covering explicit entries and default caching of uncovered fields is central.
