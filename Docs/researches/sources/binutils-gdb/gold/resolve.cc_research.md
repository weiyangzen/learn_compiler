# Research: sources/binutils-gdb/gold/resolve.cc

Source group: `group-000441-913097914167`
Grouped report: `Docs/researches/groups/group-000441-913097914167_research.md`

## `sources/binutils-gdb/gold/resolve.cc`

Purpose: implements core ELF symbol resolution and override rules for gold, including regular vs dynamic objects, strong/weak/common/undefined interactions, version/visibility propagation, plugin placeholder replacement, ODR-warning candidate tracking, and special-symbol overrides.

Important symbols/configuration:
- `Symbol::override_version`, `override_visibility`, `override_base`, `clone`, `override_base_with_special`.
- `Sized_symbol<size>::override`, `clone`, `override_with_special`.
- `Symbol_table::override`, `resolve`, `should_override`, `report_resolve_problem`, `should_override_with_special`, `override_with_special`.
- Resolution bit encoding:
  - binding: global vs weak
  - source: regular vs dynamic
  - state: defined vs undefined vs common
  - helper `symbol_to_bits(...)`
- Special behaviors:
  - target hook `parameters->target().has_resolve()` / `sized_target->resolve(...)`
  - plugin replacement phase via `plugins()->in_replacement_phase()`
  - ODR candidate tracking when weak/non-weak C++ symbols differ in type/size and `detect_odr_violations()` is enabled
  - `warn_common`, `muldefs`, `as_needed`, `relocatable` affect outcomes.

Dependencies:
- `elfcpp`, `target`, `object`, `symtab`, `plugin`.
- Target-specific resolution hook and global `parameters`.

Integration role:
- This is the linker’s central policy engine for deciding which definition/reference “wins” as objects and DSOs are merged into one symbol table.
- It also propagates side effects needed later in the pipeline, such as `in_reg_`, `in_dyn_`, `is_needed`, visibility tightening, remembered undef binding, and weak-alias synchronization.

Risks:
- `should_override` is a large cross-product switch; correctness is explicit but maintenance is fragile.
- Version/default-version handling with dynamic objects and special symbols is subtle and easy to regress.
- Plugin placeholder replacement mutates existing symbols while preserving some common-size/alignment info; corner cases likely live there.
- ODR detection is heuristic and intentionally incomplete; warnings are suggestive, not authoritative.

Study notes:
- The big switch is the core artifact to study; everything else mostly prepares inputs or applies the chosen override.
- Visibility merge rule is “most constrained wins.”
- Common symbols are treated specially throughout: override decisions and size/value maximization are distinct concerns.
