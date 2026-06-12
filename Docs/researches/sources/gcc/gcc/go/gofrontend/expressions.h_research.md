# Research: sources/gcc/gcc/go/gofrontend/expressions.h

## Purpose
- `expressions.h` is the main AST contract for Go frontend expressions. It defines the base `Expression` interface, parser-only placeholders, concrete expression subclasses, and `Numeric_constant`, which together carry expression semantics from parsing through lowering, type resolution, optimization-friendly normalization, export/import, and backend emission.
- The header is intentionally broad because most later frontend passes in `Gogo` operate by calling virtual hooks declared here such as `lower`, `flatten`, `determine_type`, `check_types`, and `get_backend`.

## Important APIs/Data Structures
- `Expression` is the central polymorphic type. Its `Expression_classification` enum is the frontend's stable taxonomy for expression nodes, and its static factory methods create parser nodes, constant nodes, calls, indexing forms, composite literals, interface helpers, and backend wrappers.
- `Expression` exposes the pass pipeline through methods like `traverse`, `lower`, `flatten`, `add_conversions`, `determine_type`, `check_types`, `copy`, `get_backend`, `convert_for_assignment`, `comparison`, `check_bounds`, and the import/export helpers.
- `Expression_list` is the shared container for ordered child expressions. It provides traversal, copying, error detection, and indexed access without introducing a separate ownership layer.
- `Parser_expression` marks AST nodes that are legal only before lowering. Nodes such as `Unknown_expression`, `Index_expression`, and `Composite_literal_expression` inherit from it and are expected to rewrite themselves before backend generation.
- Key concrete families are declared here: constants and references (`Const_expression`, `Var_expression`, `Func_expression`), operators (`Unary_expression`, `Binary_expression`, `String_concat_expression`), call nodes (`Call_expression`, `Builtin_call_expression`, `Call_result_expression`), selector/index nodes, allocation and heap nodes, composite literal constructors, channel receive nodes, interface/slice metadata nodes, and `Backend_expression`.
- `Numeric_constant` encapsulates arbitrary-precision constant values using `mpz_t`, `mpfr_t`, and `mpc_t`, plus explicit type attachment and conversion probes such as `to_unsigned_long`, `to_memory_size`, `set_type`, and `expression`.

## Control Flow
- Parsing starts by building coarse expression nodes via `Expression::make_*`. Some of those nodes are deliberately incomplete, especially selector, index, unknown-name, and composite-literal forms.
- Lowering resolves parser-only nodes into concrete runtime-relevant forms. For example, `Index_expression` lowers to array, string, or map indexing; `Composite_literal_expression` lowers to struct, array, slice, or map construction; unknown references resolve to constant, variable, function, or iota-related nodes.
- Type analysis is staged. `determine_type` and `determine_type_no_context` settle abstract constants and contextual types, then `check_types` validates operator legality, argument/result shapes, conversions, bounds rules, interface conversions, and composite literal element compatibility.
- After type checking, `flatten` and `add_conversions` normalize evaluation order and make implicit conversions explicit. Calls, receives, map indexes, slices, and bound methods all have hooks for introducing temporaries and preserving Go evaluation semantics.
- Backend generation is fully virtualized through `do_get_backend`. Some nodes never survive to that point (`Parser_expression` uses `go_unreachable()`), which makes successful lowering a hard invariant.

## Dependencies
- Direct dependencies are `operator.h` for operator codes and `runtime.h` for runtime helper selection, plus GMP/MPFR/MPC headers for constant folding storage.
- The header depends conceptually on `Gogo`, `Type`, `Function_type`, `Map_type`, `Struct_type`, `Interface_type`, `Named_object`, `Translate_context`, `Statement_inserter`, and several import/export helper types through forward declarations.
- Backend coupling is explicit through `Bexpression`, `Btype`, and `Bvariable`, making this header the bridge from frontend AST shape to backend IR requests.

## Integration Points
- `go.cc` drives the global pass order, and most of those passes ultimately dispatch into the hooks declared here through `Gogo` methods such as lowering, type checking, conversion insertion, evaluation ordering, flattening, and export generation.
- `go-optimize` and `go-dump` do not appear directly here, but AST transformations and dump support rely on node-local `do_dump_expression` and lowering behavior declared in this header.
- `go-diagnostics` is indirectly integrated because many `check_types`, constant-evaluation, and lowering helpers report user-visible errors through frontend diagnostic utilities.
- Runtime integration is encoded in helpers like `check_bounds`, interface packing/unpacking, type-descriptor construction, recover thunk support, and builtin call lowering.

## Risks
- This header encodes many stage invariants without enforcement from the type system. Calling `get_backend` on parser-only nodes or before successful lowering/type resolution leads to `go_unreachable()` paths or malformed IR.
- Constant handling mixes multiple arbitrary-precision representations and delayed typing. Mistakes in `Numeric_constant::set_type`, operator folding, or negative-zero handling can silently change language semantics.
- Evaluation-order correctness is distributed across many node types via `flatten`, `must_eval_in_order`, traversal order vectors, temporaries, and specialized lowering. Regressions here are likely to be semantic rather than compile-time failures.
- Several nodes cache mutable state such as call lowering results, map value pointers, function descriptor variables, thunk lookups, or nil-check decisions. If a pass runs out of order or a node is reused unexpectedly, stale cached state can leak across stages.

## Test/Build Signals
- The header has many compile-time signals: pure virtual methods on `Expression`, `Parser_expression` backend traps, and constructor invariants like index/vector size assertions in array construction.
- Build integration is strong because nearly every Go frontend translation unit includes or depends on these declarations; type or signature drift here would cause widespread compilation failures.
- Runtime behavior signals come from the presence of dedicated hooks for dumping, export/import, constant folding, and backend emission. There are no tests in the file itself, so confidence depends on broad frontend integration tests that exercise parsing, typing, lowering, and codegen.
