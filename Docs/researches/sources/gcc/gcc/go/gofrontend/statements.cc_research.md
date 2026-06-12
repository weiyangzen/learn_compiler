# Research: sources/gcc/gcc/go/gofrontend/statements.cc

## Purpose

This file is the central implementation of Go frontend statement IR handling for the GCC Go frontend. It defines the `Statement` base class, a large set of concrete statement subclasses, and the per-statement lifecycle used by the frontend: traversal, type determination, type checking, lowering into simpler IR, optional export/import serialization, AST dumping, and final backend emission via `Bstatement*`.

In practice, `statements.cc` is where high-level Go statement forms are normalized into a smaller set of explicit operations that are easier for later frontend and backend passes to consume. Complex source constructs such as tuple assignments, map assignments, type assertions, `select`, `switch`, `for`, and `range` are rewritten here into temporaries, runtime calls, labels, and simple assignments. The file also contains special-case optimizations and semantic-preservation rewrites, especially around evaluation order, interface conversions, goroutine/defer thunks, and range-clear patterns.

## Important APIs And Data Structures

### Core statement protocol

- `Statement`
  - Stores `classification_` and `location_`.
  - Provides generic entry points such as `traverse`, `traverse_contents`, `determine_types`, `get_backend`, `dump_statement`, `set_is_error`, and `report_error`.
  - Delegates real work to subclass hooks like `do_traverse`, `do_determine_types`, `do_check_types`, `do_lower`, `do_flatten`, `do_add_conversions`, `do_get_backend`, `do_export_statement`, and `do_dump_statement`.
- `Statement::import_statement`
  - Deserializes statement forms from export data.
  - Recognizes blocks, returns, temporaries, variable declarations, `if`, labels, gotos, and plain assignments/expression statements.
- Factory methods such as `Statement::make_assignment`, `make_temporary`, `make_block_statement`, `make_if_statement`, `make_select_statement`, `make_for_range_statement`
  - Centralize construction of concrete statement nodes.

### Statement subclasses and responsibilities

- `Variable_declaration_statement`
  - Owns variable init typing, lowering, flattening, interface conversion insertion, and backend initialization.
  - Has special heap initialization logic for address-taken locals by calling runtime `new`.
- `Temporary_statement`
  - Represents compiler-generated temporaries.
  - Tracks explicit type vs inferred type, address-taken state, escaping value state, and backend temporary variable creation.
- `Assignment_statement`
  - Handles plain assignments, including map index assignment lowering and write-barrier omission hints for some self-slice/self-string updates.
- `Assignment_operation_statement`
  - Represents `+=`, `-=`, shifts, and related operators, but lowers them to ordinary assignment after preserving single LHS evaluation.
- `Tuple_assignment_statement`
  - Implements parallel RHS evaluation using temporaries.
- `Tuple_map_assignment_statement`
  - Lowers `v, ok = m[k]` through runtime map access calls and temporaries.
- `Tuple_receive_assignment_statement`
  - Lowers two-result channel receive.
- `Tuple_type_guard_assignment_statement`
  - Lowers `v, ok = i.(T)` into runtime interface conversion/assertion calls.
- `Expression_statement`, `Block_statement`, `Inc_dec_statement`
  - Preserve simpler source-level constructs and lower increment/decrement into assignment operations.
- `Thunk_statement`, `Go_statement`, `Defer_statement`
  - Implement goroutine/defer lowering, including synthetic thunk generation when the call cannot be encoded as a simple runtime call.
- `Return_statement`
  - Rewrites explicit return values into assignments to result variables followed by a naked return.
- `Bc_statement`, `Goto_statement`, `Goto_unnamed_statement`, `Label_statement`, `Unnamed_label_statement`
  - Model low-level control flow.
- `If_statement`, `Switch_statement`, `Constant_switch_statement`, `Type_switch_statement`, `Select_statement`, `For_statement`, `For_range_statement`
  - Own structured control flow and most major lowering logic.

### Helper traversals and clause containers

- `Move_subexpressions`
  - Extracts top-level subexpressions into temporaries, optionally skipping a prefix.
- `Move_ordered_evals`
  - Detects expressions with evaluation-order dependencies and forces sequencing through temporaries.
- `Case_clauses` and nested `Case_clause`
  - Store ordinary switch cases, check case comparability, detect duplicate integer constants during backend formation, and lower non-constant switches to condition chains.
- `Type_case_clauses` and nested `Type_case_clause`
  - Store type-switch clauses, validate interface compatibility, detect duplicate types, and lower to descriptor-based tests.
- `Select_clauses` and nested `Select_clause`
  - Model `select` cases, precompute send/receive registrations, and produce a runtime-driven dispatch switch.

### External IR and backend-facing data

- `Block`
  - Used everywhere as the container for statement sequences during lowering.
- `Expression`, `Expression_list`, `Type`, `Named_object`, `Function`, `Function_type`, `Map_type`, `Channel_type`, `Struct_type`, `Array_type`
  - The file relies heavily on these frontend IR types for typing and construction.
- `Translate_context`, `Backend`, `Bstatement`, `Bexpression`, `Bblock`, `Bfunction`, `Bvariable`, `Blabel`
  - Used for final translation into backend IR.

## Control Flow

### Common per-statement lifecycle

Most statement classes participate in the same staged pipeline:

1. Traversal via `Statement::traverse` and subclass `do_traverse`.
2. Type determination via `determine_types`.
3. Type checking via subclass checks.
4. Lowering of high-level constructs into simpler statements and blocks.
5. Flattening and explicit conversion insertion where interface or multi-evaluation hazards exist.
6. Backend translation via `do_get_backend`.
7. Optional export/import and AST dumping for serialization/debugging.

This file’s main architectural role is that lowering happens before backend conversion, and many subclasses mark their backend hook as unreachable because they expect to be rewritten into simpler forms first.

### Evaluation-order preservation

Evaluation order is a recurring concern. `Move_ordered_evals` recursively inspects expressions, and `Move_subexpressions` extracts top-level operands into temporaries. This pattern is used before rewriting:

- map assignments
- compound assignments
- tuple assignments
- tuple receives and type assertions
- select clause setup

The goal is to preserve Go semantics while converting side-effecting expressions into explicit temporaries.

### Assignment family

- Plain assignments check addressability or map-index/sink legality, then may lower map writes into runtime `mapassign*` calls.
- Compound assignments lower to ordinary assignment with a copied LHS expression so the LHS is evaluated once.
- Tuple assignments first evaluate RHS values into temporaries, then emit per-target assignments.
- Specialized tuple forms for map lookup, receive, and type assertion each lower into explicit temporaries plus runtime calls.

### Thunk generation for `go` and `defer`

`Thunk_statement::simplify_statement` is one of the most structurally important flows in the file.

- It decides whether a `go`/`defer` call is “simple”.
- If not simple, it synthesizes a struct containing captured call state.
- It synthesizes a new frontend function via `build_thunk`.
- It rewrites the original statement into a simple `go` or `defer` call that passes a pointer to the struct.

`build_thunk` then:

- creates a synthetic function type
- optionally adds defer/recover plumbing
- reconstructs the original call from the thunk parameter struct
- lowers, converts, and flattens the new function body

This is the main bridge from source-level concurrency statements to runtime-call-compatible forms.

### Structured control flow lowering

- `Return_statement` turns explicit returns into assignments to result variables followed by a naked return, which supports panic/recover semantics.
- `Switch_statement`
  - emits `Constant_switch_statement` when switching on integer constants only
  - otherwise lowers into a temporary plus chained `if`/`goto` logic
- `Type_switch_statement`
  - extracts the interface type descriptor
  - lowers each case into explicit descriptor/interface tests
- `Select_statement`
  - has dedicated fast paths for zero-case, one-case, and two-case-with-default forms
  - otherwise allocates `scase` and `order` temporaries, registers each clause, calls runtime `selectgo`, and later dispatches on the returned index
- `For_statement`
  - lowers into labels, gotos, optional entry test, explicit continue label, and break label
- `For_range_statement`
  - first classifies the ranged type
  - may apply clear-pattern optimizations
  - lowers into an ordinary `For_statement` specialized per array, slice, string, map, or channel iteration strategy

### Range specialization

`For_range_statement` has several distinct lowering strategies:

- arrays and slices use explicit index and length temporaries
- strings use rune decoding with ASCII fast path and runtime `decoderune`
- maps use runtime iterator state via `mapiterinit` and `mapiternext`
- channels use repeated tuple receive with `ok` testing and a generated break

The file also recognizes two optimization patterns:

- `for k := range m { delete(m, k) }` -> runtime `mapclear`
- `for i := range a { a[i] = zero }` -> bulk clear using `memclr`/`memset`

## Dependencies

This file directly includes and depends on:

- `go-system.h`
- `go-c.h`
- `go-diagnostics.h`
- `types.h`
- `expressions.h`
- `gogo.h`
- `export.h`
- `import.h`
- `runtime.h`
- `backend.h`
- `statements.h`
- `ast-dump.h`

Functional dependency patterns visible in the implementation:

- Diagnostics
  - `go_error_at`, `go_debug`, `go_assert`, `go_unreachable`, `saw_errors`
- Type system
  - `Type::are_assignable`, `Type::are_identical`, `Type::are_compatible_for_binop`, `Type::make_*`, descriptor helpers, pointer/interface/query helpers
- Expression IR
  - construction of literals, calls, conversions, field references, dereferences, temporaries, tuple call-result projections, address-of, comparisons, compound expressions
- Runtime bridge
  - heavy use of `Runtime::make_call` for maps, channels, select, decoderune, defer/go support, type assertions, memory clearing, and control traps
- Backend bridge
  - translation through `context->backend()` into generic backend statements and expressions
- Serialization
  - `Export_function_body` and `Import_function_body` for statement import/export
- AST/debug view
  - `Ast_dump_context`

## Integration Points

### With the frontend pass pipeline

This file is wired into the core frontend passes through methods that are expected to be called from broader `Gogo` and `Block` processing:

- type determination and checking for statements inside blocks
- lowering through `gogo->lower_block` and `gogo->lower_expression`
- conversion insertion through `gogo->add_conversions_in_block`
- flattening through `gogo->flatten_block`
- thunk simplification via `Gogo::simplify_thunk_statements`

The file does not own the overall pass scheduler, but it provides most of the statement-local transformations used by that scheduler.

### With runtime lowering

Many statement forms only become executable through runtime helpers. Important integration surfaces include:

- maps: `MAPASSIGN*`, `MAPACCESS2*`, `MAPITERINIT`, `MAPITERNEXT`, `MAPCLEAR`
- channels/select: `CHANSEND`, `CHANRECV2`, `SELECTGO`, `SELECTNBSEND`, `SELECTNBRECV`, `BLOCK`
- interface/type assertions: `IFACEE2*`, `IFACEI2*`, `IFACET2IP`, `EQTYPE`
- concurrency/defer: `GO`, `DEFERPROC`, `DEFERPROCSTACK`, `SETDEFERRETADDR`, `PANIC_GO_NIL`
- string iteration: `DECODERUNE`
- memory clear optimization: `MEMCLRHASPTR`, `BUILTIN_MEMSET`
- safety/unreachable helpers: `UNREACHABLE`

### With export/import

Statement serialization is only partially supported in this file, but the supported forms are important integration points for package export data:

- block statements
- returns
- temporaries
- variable declarations
- if statements
- labels and gotos
- simple assignments / expression statements

This creates a symmetry requirement between `do_export_statement` and `do_import`.

### With backend generation

Simple or already-lowered statements emit backend IR directly. Higher-level forms often rely on lowering first and mark backend emission as unreachable until normalized. This is a strong integration contract: callers must run the lowering pipeline before backend emission for classes like compound assignment, tuple forms, type switch, select, and loop sugar.

## Risks

### Lowering order is correctness-critical

Many classes assume prior passes have already run. Examples include:

- `do_get_backend` methods that call `go_unreachable()`
- thunk rewriting that reruns local type determination after synthetic insertion
- return lowering that depends on result variables already existing

If pass ordering changes, this file is likely to fail with hard assertions rather than degrade gracefully.

### Evaluation-order rewrites are subtle

The file contains many manual temporary insertion rules. Bugs here would cause semantic drift for:

- side-effecting LHS expressions
- interface conversions with non-multi-eval-safe RHS values
- map key/value ordering
- select channel/value evaluation order

These paths are inherently high-risk because they preserve source semantics through explicit IR surgery.

### Runtime ABI coupling

The lowering logic is tightly coupled to runtime helper signatures, special fast-path variants, and struct layouts such as defer records and map iterators. Any runtime ABI drift would break this file’s generated IR.

### Serialization fragility

Import/export parsing is string-based and uses exact textual markers such as `"var "`, `"goto "`, `":"`, `"return"`, `"{"`, and `" = "`. This is compact but brittle. A mismatch between exporter and importer formats will surface as parse errors or misconstructed IR.

### Optimization pattern matching is narrow

The range-clear rewrites depend on very specific body shapes. This is safe but easy to misunderstand: semantically equivalent loops that differ syntactically will not optimize, and partially matched forms could become a maintenance trap.

### Heavy reliance on assertions after earlier error reporting

The implementation often uses `go_assert(saw_errors())` when continuing after invalid intermediate states. That helps avoid cascading crashes, but it also means unusual malformed states can be hard to reason about without reproducing the exact earlier failure.

## Test/Build Signals

This file exposes several signals about how it expects to be validated, even without inspecting any external tests:

- Assertion density is high.
  - `go_assert` and `go_unreachable` are used as internal consistency guards, indicating the file relies on phase invariants and debug builds to catch pipeline misuse.
- Error reporting is explicit and user-facing.
  - Many branches emit targeted diagnostics for assignment legality, shift/division errors, invalid channel operations, impossible type-switch cases, duplicate switch cases, and bad import data.
- Import/export round-trip stability matters.
  - Multiple statement classes implement both export and import logic, so serialization round-trip testing is an implied requirement.
- Lowering coverage is essential.
  - Many complex statements have no direct backend implementation, so tests need to exercise the lowering pipeline before backend generation.
- Runtime-backed constructs need integration testing.
  - Map operations, channel operations, type assertions, `select`, `go`, `defer`, and range iteration all depend on runtime helper calls and would require execution-level validation to catch ABI or semantic regressions.
- Optimization hooks are observable.
  - `gogo->debug_optimization()` gates debug messages for stack-allocated defers and range-clear rewrites, which implies an intended validation path for optimization-trigger behavior.
- No build/test commands were run for this report.
  - This report is based solely on `sources/gcc/gcc/go/gofrontend/statements.cc`, per the task restriction.
