## `sources/binutils-gdb/gdb/ada-casefold.h`

Purpose: generated Unicode case-fold table for GDB’s Ada support. The file is data-only, marked read-only, and regenerated via `./ada-unicode.py`; it is not a standalone header API.

Important symbols/configuration:
- The body is a flat sequence of 4-integer records like `{start, end, delta_a, delta_b}`.
- Visible ranges cover ASCII, Latin, Greek, Cyrillic, Armenian, Georgian, fullwidth Latin, and other Unicode blocks.
- The representation is compact and arithmetic-driven: many entries are contiguous ranges with constant offsets, while special cases use singleton records and unusual offsets.

Dependencies:
- Build-time dependency on `ada-unicode.py`.
- Runtime dependency on some surrounding consumer that defines the record type / array and interprets these tuples; this file itself provides only initializer fragments.

Integration role:
- Supports Ada-oriented case-insensitive handling over UTF-32 code points inside GDB.
- Because the file is only raw table entries, it is likely included into a larger table definition rather than compiled alone.

Risks:
- Manual edits will be overwritten on regeneration.
- The consumer must interpret the 4-field encoding exactly; any mismatch corrupts folding behavior silently.
- The visible format encodes numeric remappings, not arbitrary multi-code-point expansions, so any full Unicode folding behavior beyond simple mapped code points would need separate handling.

Study notes:
- Treat this as generated ABI-like data: review the generator and the consumer together, not this file in isolation.
- The strongest semantic clues are the comments and the regular offset patterns, especially ASCII `{65, 90, 0, 32}` / `{97, 122, -32, 0}`.

## `sources/binutils-gdb/gdb/ada-exp.h`

Purpose: Ada-specific expression-evaluation interface for GDB. This header declares helper entry points and a large set of `expr::operation` subclasses that adapt the generic expression engine to Ada semantics.

Important symbols/configuration:
- Top-level evaluator hooks:
  - `ada_unop_neg`, `ada_atr_tag`, `ada_abs`
  - `ada_mult_binop`, `ada_binop_minmax`, `ada_binop_exp`
  - `ada_pos_atr`, `ada_atr_enum_rep`, `ada_atr_enum_val`, `ada_val_atr`
- `expr::ada_resolvable`:
  - Core Ada resolution interface.
  - `resolve(...)` allows parse-time semantic resolution, including “deproceduring” a zero-arg symbol into a call.
  - `replace(...)` can swap the node for another operation; default behavior wraps a resolved object in a function call.
- Wrapper / leaf operations:
  - `ada_wrapped_operation` adds Ada-specific conversion behavior around generic operations.
  - `ada_string_operation`, `ada_char_operation` preserve Ada literal semantics.
  - `ada_var_value_operation` and `ada_var_msym_value_operation` specialize symbol evaluation/cast behavior.
- Type/attribute/range operations:
  - `ada_qual_operation` for `TYPE'(EXP)`.
  - `ada_atr_size_operation`, `ada_unop_atr_operation`, and template `ada_atr_operation<FUNC>` for Ada attributes.
  - `ada_unop_range_operation`, `ada_ternop_range_operation`, `ada_binop_in_bounds_operation`.
- Operator nodes:
  - Aliases map generic node templates to Ada evaluator hooks, e.g. `ada_neg_operation`, `ada_binop_mul_operation`, `ada_binop_exp_operation`.
  - `ada_binop_addsub_operation` and `ada_binop_equal_operation` override generic arithmetic/comparison semantics.
- Structured access/calls:
  - `ada_structop_operation` adds field completion prefix handling.
  - `ada_funcall_operation` is also `ada_resolvable`, so call-vs-reference decisions can be deferred.
  - `ada_ternop_slice_operation` is both evaluatable and resolvable for slice-vs-call ambiguity.
- Assignment / aggregate machinery:
  - `ada_assign_operation` stores temporary LHS state and supports Ada target-name `'@'` via `ada_target_operation`.
  - `aggregate_assigner` tracks container/LHS/bounds/already-assigned indices and exposes `assign`, `add_interval`, `current_value`.
  - Aggregate component hierarchy: `ada_component`, `ada_aggregate_operation`, `ada_aggregate_component`, `ada_positional_component`, `ada_others_component`.
  - Aggregate choice/association hierarchy: `ada_association`, `ada_choices_component`, `ada_index_var_operation`, `ada_discrete_range_association`, `ada_name_association`.
- `ada_concat_operation` provides Ada-specific concatenation.

Dependencies:
- Direct include: `expop.h`.
- Heavy dependency on GDB expression/value infrastructure: `value`, `type`, `expression`, `block`, `objfile`, `ui_file`, `agent_expr`, `axs_value`, `completion_tracker`, `innermost_block_tracker`, and generic operation templates such as `tuple_holding_operation`, `maybe_constant_operation`, `binop_operation`, `unop_operation`, `assign_operation`, `structop_base_operation`, `concat_operation`.
- Uses raw pointers extensively for GDB-owned objects and `operation_up` / `unique_ptr` for expression tree ownership.

Integration role:
- This is the Ada language binding layer for GDB’s expression parser/evaluator.
- It bridges parsing, semantic resolution, completion, expression dumping, evaluation, and agent-expression generation.
- The design relies on generic operation templates from the core engine, with Ada-specific nodes only where semantics diverge.

Risks:
- Parser and evaluator are tightly coupled: several classes exist mainly to preserve Ada parse-time ambiguity until resolution (`ada_resolvable`, slices, char literals, function calls).
- Stateful evaluation exists in `ada_assign_operation`, `ada_target_operation`, and aggregate helpers; reentrancy and ordering matter.
- Lifetime correctness depends on external ownership for many raw pointers (`type *`, `value *`, `block *`, `ada_assign_operation *`).
- Some helper APIs encode “doesn’t really matter” opcodes for bookkeeping nodes, which is fine internally but can complicate tooling/debug assumptions.
- Aggregate assignment logic is complex and easy to regress because it mixes interval tracking, index variables, repeated evaluation, and nontrivial Ada syntax forms.

Study notes:
- Read this header as an AST/schema for Ada expressions in GDB.
- The highest-value areas to follow into implementation are:
  - `ada_resolvable` resolution flow
  - assignment + `'@'` handling
  - aggregate assignment classes
  - attribute operations and slice/function-call ambiguity
- `do_generate_ax` overrides identify nodes that need special support when lowering expressions into agent expressions, not just normal evaluation.
