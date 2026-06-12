# Research: sources/gcc/gcc/analyzer/svalue.cc

## Purpose
Implements the behavior of the symbolic value hierarchy declared in `svalue.h`. This file is the operational core for analyzer value printing, deterministic comparison, liveness, value-range extraction, merge/widen logic, visitor traversal, and folding of symbolic memory slices. It also provides most concrete subclass behavior except for pieces intentionally implemented elsewhere, such as `setjmp_svalue`.

## Important APIs/data structures
- Base `svalue` functionality:
  - debug/dump helpers: `dump`, `get_desc`, `to_json`, `make_dump_widget`
  - user-facing formatting: `maybe_print_for_user`
  - semantic helpers: `maybe_get_constant`, `maybe_get_region`, `maybe_undo_cast`, `unwrap_any_unmergeable`
  - merge logic: `can_merge_p`
  - liveness: `live_p`, `implicitly_live_p`
  - ordering: `cmp_ptr`, `cmp_ptr_ptr`, plus constant comparators `cmp_csts_same_type`, `cmp_csts_and_types`
  - structural reasoning: `involves_p`, `extract_bit_range`, `maybe_fold_bits_within`, `all_zeroes_p`, `maybe_get_deref_base_region`, `maybe_get_type_from_typeinfo`, `maybe_get_value_range_1`
- Helper classes/functions:
  - `auto_add_parens`
  - `involvement_visitor`
  - `type_can_have_value_range_p`
  - `tristate_from_boolean_tree_node`
  - `infix_p`
- High-signal subclass methods:
  - `region_svalue::eval_condition`
  - `constant_svalue::eval_condition`
  - `constant_svalue::maybe_fold_bits_within`
  - `unaryop_svalue::maybe_get_value_range_1`
  - `binop_svalue::maybe_get_value_range_1`
  - `repeated_svalue::maybe_fold_bits_within`
  - `bits_within_svalue::maybe_fold_bits_within`
  - `widening_svalue::get_direction`
  - `widening_svalue::eval_condition_without_cm`
  - `conjured_svalue::lhs_value_p`

## Control flow
The file has several distinct flows.

### Printing and serialization flow
1. `dump` and `get_desc` dispatch to `dump_to_pp`.
2. `make_dump_widget` builds a typed tree widget, optionally appending value-range information.
3. `maybe_print_for_user` attempts specialized rendering for constants, initial values, casts, and simple arithmetic; if that fails, it asks `region_model` for a representative tree.

### Merge flow
`svalue::can_merge_p` applies layered rejection and fallback:
1. Require compatible types.
2. Reject unmergeable and poisoned values.
3. Reject null/non-null pointer merges.
4. Reject values with non-purgable state via `model_merger`.
5. Reject pointers to distinct non-string base regions.
6. Prefer widening patterns for constant evolution and certain `BINOP`/`WIDENING` shapes.
7. Reuse existing widening values when reaching a fixed point.
8. Fall back to an unknown svalue if types match but specific merge rules do not.

### Liveness flow
1. `live_p` first checks explicit membership in a live set.
2. If absent, it delegates to subclass `implicitly_live_p`.
3. Subclasses propagate liveness through contained values or region/store state.

### Ordering flow
`cmp_ptr` imposes a deterministic total order:
1. Compare pointer identity.
2. Compare `svalue_kind`.
3. Compare type UID.
4. Compare subclass-specific payloads recursively, including regions, constants, operands, binding maps, statement UIDs, and tracked inputs.

### Folding/range reasoning flow
- `maybe_fold_bits_within` lets subclasses collapse `BITS_WITHIN` over known shapes
- `constant_svalue`, `unknown_svalue`, `poisoned_svalue`, `repeated_svalue`, `bits_within_svalue`, and `compound_svalue` each implement targeted simplifications
- Unary and binary operations use GCC `range_op_handler` to derive `value_range` objects when operand ranges are available

## Dependencies
- Includes GCC middle-end facilities: pretty printers, constant folding, diagnostics, value relations, range operations
- Includes analyzer infrastructure: logging, call strings, program points, store, `svalue.h`, `region-model.h`
- Uses many external analyzer concepts without defining them here: `region`, `region_offset`, `binding_cluster`, `store`, `model_merger`, `supernode`, `concrete_binding_map`, `visitor`
- `setjmp_svalue` is declared in `svalue.h` but intentionally implemented elsewhere, noted explicitly in this file

## Integration points
- Called heavily by `region_model` for comparisons, condition evaluation, liveness, and user-visible diagnostics
- Cooperates with `region_model_manager` to create canonical unknown, poisoned, widening, repeated, bits-within, cast, int-constant, and compound values
- Supplies deterministic ordering for collections and dumps
- Feeds path diagnostics through readable rendering and JSON/text-art representations
- Bridges analyzer symbolic reasoning with GCC value-range infrastructure

## Risks
- `can_merge_p` is policy-heavy and subtle; a small change can alter path explosion, false positives, or missed diagnostics
- Widening logic recognizes specific expression shapes only; unsupported loop idioms will degrade to `UNKNOWN`
- `widening_svalue::eval_condition_without_cm` handles ascending cases more precisely than descending ones, so precision is asymmetric by design
- `maybe_get_deref_base_region` only peels `POINTER_PLUS_EXPR`; more complex pointer arithmetic or casts return `nullptr`
- Recursive comparison and visitor traversal assume acyclic symbolic structure as maintained by managers; accidental cycles elsewhere would be hazardous
- `compound_svalue::maybe_fold_bits_within` reconstructs partially trimmed maps and relies on bit-range math being exact

## Test/build signals
- Large implementation file under `#if ENABLE_ANALYZER`
- Many `gcc_assert`/`gcc_unreachable` checks encode invariants for kinds, types, and supported constant forms
- Debug-oriented dump support and stable comparator logic strongly suggest regression sensitivity in analyzer selftests and dump-based tests
- The split note for `setjmp_svalue` is a build signal: this file is not the full implementation of the declared hierarchy
