# Research: sources/gcc/gcc/algol68/a68-parser-taxes.cc

## Purpose
This file builds and finalizes the Algol 68 front-end symbol-table layer after the parser has produced a tree. It assigns lexical environments to tree regions, records declarations as `TAG_T` entries, binds identifier and indicant uses back to those tags, marks auxiliary uses, and emits declaration-related diagnostics such as hidden or unused tags.

## Important APIs/data structures
- `a68_collect_taxes(NODE_T *p)`: main driver that runs tag extraction, parameter/specifier handling, generator/picture/routine/format taxation, and post-pass operator checks.
- `a68_add_tag(TABLE_T *s, int a, NODE_T *n, MOID_T *m, int p)`: allocates and inserts a `TAG_T` into one of a `TABLE_T`'s linked lists (`IDENTIFIERS`, `INDICANTS`, `LABELS`, `OPERATORS`, `MODULES`, `PRIO`, `ANONYMOUS`).
- `a68_find_tag_global`, `a68_first_tag_global`, `a68_is_identifier_or_label_global`, and local helper `find_tag_local`: tag lookup primitives across local or enclosing tables.
- `a68_preliminary_symbol_table_setup` and `a68_finalise_symbol_table_setup`: two-stage assignment of `TABLE_T` instances to parse-tree ranges.
- `a68_fill_symbol_table_outer`, `a68_reset_symbol_table_nest_count`, `a68_set_nest`, `a68_set_proc_level`: annotate tables/nodes with nesting, outer links, and procedure depth.
- `a68_mark_moids`, `a68_mark_auxilliary`, `a68_warn_for_unused_tags`, `a68_jumps_from_procs`: later semantic/accounting passes that set `USE` flags and validate jump targets.
- Core structures are `NODE_T` parse nodes, `TABLE_T` lexical environments, `TAG_T` symbol entries, and `MOID_T` mode descriptors.

## Control flow
- `a68_collect_taxes` is the orchestration entry point. It first extracts declarations (`tax_tags`, `tax_specifiers`, `tax_parameters`, `tax_for_identifiers`, `tax_routine_texts`, `tax_pictures`, `tax_format_texts`, `tax_generators`), then binds unresolved identifier/indicant nodes to existing tags, then checks operator-relation constraints.
- Declaration helpers such as `tax_identity_dec`, `tax_variable_dec`, `tax_proc_dec`, `tax_op_dec`, `tax_module_dec`, and `tax_prio_dec` walk subtrees, compute the relevant `MOID_T`, and populate the current `TABLE_T`.
- Preliminary symbol-table setup walks the tree before bottom-up parsing is complete and creates coarse lexical ranges for constructs like `BEGIN...END`, `IF`, `CASE`, `WHILE`, `ACCESS`, and `DEF`.
- Final symbol-table setup revisits the tree after parsing, refines lexical levels, patches special cases such as routine/specifier ranges and `FOR` identifiers, and threads `PREVIOUS` table links.
- Post-parse helpers then rebind routine/format tags to moved tree nodes, mark live modes/tags, and diagnose unused declarations and undeclared jump labels.

## Dependencies
- Includes `a68.h` for all front-end shared types, parser helpers, diagnostics, mode predicates, and global state macros.
- Includes `a68-pretty-print.h` because some diagnostics format modes and attributes with Algol-68-specific `%e` tokens.
- Relies on parser helpers from other files: `a68_is_new_lexical_level`, `a68_is_one_of`, `a68_whether`, `a68_add_token`, `a68_find_tag_global`, `a68_warning`, `a68_error`, `a68_inform`, and mode-related predicates/macros.
- Depends heavily on GCC support routines such as `ggc_cleared_alloc`, `gcc_assert`, and `gcc_unreachable`.

## Integration points
- Called from `a68_parser` after moid collection and before post-parser/mode-checker stages.
- Produces `TAG_T`/`TABLE_T` state consumed later by the mode checker, coercion inserter, scope checker, lowering code, and diagnostics.
- Encodes prelude interaction through `A68_STANDENV`, including special handling for lengthety-mapped standard procedures such as `short sqrt`/`long sqrt`.
- Module, operator, priority, and routine tags established here become the front-end contract used by imports/exports and later lowering.

## Risks
- This file couples many independent concerns: lexical range construction, declaration extraction, binding, and warning generation. A change in one traversal can silently affect later passes.
- The two-phase table setup has targeted fixups for `WHILE`/`ALT_DO` and `DEF`/`POSTLUDE`; those are fragile because they depend on exact tree shape.
- Hidden-declaration warnings depend on table ancestry and special treatment of the standard environment, so incorrect `PREVIOUS` links can produce misleading diagnostics.
- `bind_lengthety_identifier` hardcodes a whitelist of mappable standard names. New standard procedures need manual updates or resolution will remain inconsistent.
- Jump validation mutates the table by inserting placeholder label tags on bad input before emitting errors, which can mask secondary failures if later passes assume tags are valid.

## Test/build signals
- The file exports a large portion of the parser/symbol-table API through declarations mirrored in `a68.h`, indicating it is on the critical compile path.
- Frequent use of `gcc_assert` and `gcc_unreachable` shows invariants are expected to be enforced in checking builds.
- No standalone tests live here; useful signals are successful end-to-end parsing, correct hidden/unused-tag diagnostics, and stable lowering/scope behavior on sources with nested clauses, `FOR` loops, modules, routines, and jumps.
