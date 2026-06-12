# Research: sources/gcc/gcc/go/gofrontend/statements.h

## Purpose

`statements.h` declares the Go frontend statement hierarchy used to represent, validate, lower, serialize, traverse, and eventually translate Go statements into backend IR. It is the main abstraction boundary between parsed statement forms and later compiler phases such as type checking, lowering of high-level constructs, export/import, AST dumping, and backend generation.

## Important APIs/Data Structures

- `Statement`
  - Abstract base class for all statement nodes.
  - Stores `Statement_classification` and source `Location`.
  - Exposes factory helpers such as `make_assignment`, `make_if_statement`, `make_select_statement`, `make_for_range_statement`, and import/export helpers.
  - Defines the common phase hooks: `traverse`, `lower`, `flatten`, `determine_types`, `check_types`, `inlining_cost`, `export_statement`, `add_conversions`, `get_backend`, and `dump_statement`.
  - Uses controlled downcasts via `convert<...>()` and typed accessors like `assignment_statement()` or `switch_statement()`.

- `Statement::Statement_classification`
  - Enumerates all supported statement kinds, including parser-only/high-level forms such as `STATEMENT_FOR`, `STATEMENT_SWITCH`, `STATEMENT_TYPE_SWITCH`, and lowering artifacts such as tuple assignment variants.
  - The comment explicitly says some parser-created forms disappear during lowering.

- Concrete statement subclasses
  - `Assignment_statement`: tracks `lhs_`, `rhs_`, and a write-barrier suppression flag.
  - `Temporary_statement`: models synthesized temporaries and tracks escape/address-taken/use-count state plus backend variable storage.
  - `Variable_declaration_statement`: marks a declaration point for a `Named_object`.
  - `Return_statement`: keeps a function backpointer and return expressions plus flags for type/lowering state.
  - `Expression_statement`: wraps a standalone expression and whether its value is explicitly ignored.
  - `Block_statement`: embeds a `Block` and carries `is_lowered_for_statement_`.
  - `Send_statement`, `Go_statement`, `Defer_statement`, `Goto_statement`, `Label_statement`, `If_statement`, `For_statement`, `For_range_statement`, `Switch_statement`, `Type_switch_statement`, `Select_statement`.

- Clause containers
  - `Select_clauses` with nested `Select_clause`.
  - `Case_clauses` with nested `Case_clause`.
  - `Type_case_clauses` with nested `Type_case_clause`.
  - These classes package parsed clause lists, expose traversal/type-check/lowering entry points, and keep per-clause metadata such as default/fallthrough/case-index state and source locations.

- Backend-facing types
  - `Bstatement`, `Bexpression`, `Bvariable`, and `Translate_context` appear throughout as the bridge to backend IR.

## Control Flow

- Construction
  - Parsing or import code creates statements through `Statement` factory methods or `do_import` helpers on specific subclasses.
  - High-level syntax can initially exist in parser-oriented forms such as `For_statement`, `For_range_statement`, `Switch_statement`, `Type_switch_statement`, and tuple-assignment variants.

- Tree traversal and semantic passes
  - `traverse` delegates to virtual `do_traverse` and helper walkers for expressions, expression lists, and types.
  - `determine_types`, `check_types`, and `add_conversions` are phase hooks for semantic refinement.
  - `inlining_cost` and `export_statement` indicate a path where some statements participate in exportable inline bodies.

- Lowering and flattening
  - `lower` simplifies statements immediately after parsing.
  - `flatten` runs after evaluation-order handling to normalize statement structure further.
  - Several classes explicitly lower complex source constructs:
    - `Select_statement` can lower one-case and two-case-with-default forms specially.
    - `Select_clauses` and `Select_clause` lower send/receive operations and assign runtime case indexes.
    - `For_statement` and `For_range_statement` lower loop syntax into simpler forms; range lowering is split by operand kind with helpers for arrays, slices, strings, maps, and channels.
    - `Switch_statement` lowers nonconstant switches through `Case_clauses::lower`.
    - `Type_switch_statement` lowers to `if` and `goto` structures via `Type_case_clauses::lower`.
    - `Thunk_statement` rewrites `go`/`defer` calls, potentially building helper structs and thunks.

- Fallthrough and termination analysis
  - `may_fall_through` is virtual and used to reason about whether control can reach the next statement.
  - Terminal statements like `Return_statement` and goto variants override it to return false.
  - Clause container classes also propagate fallthrough behavior for `select`, `switch`, and type-switch constructs.

- Backend generation
  - Simple statements implement `do_get_backend`.
  - Some high-level forms deliberately make backend translation unreachable in this header (`For_statement`, `For_range_statement`, `Switch_statement`, `Type_switch_statement`), implying they must be lowered before backend conversion.

## Dependencies

- Direct include
  - `operator.h` for `Operator`, used by assignment-operation construction.

- Forward-declared frontend/compiler types
  - AST and semantic types: `Expression`, `Expression_list`, `Type`, `Struct_type`, `Map_type`, `Map_index_expression`, `Receive_expression`, `Call_expression`, `Typed_identifier_list`.
  - Scope/control-flow objects: `Block`, `Label`, `Unnamed_label`, `Named_object`, `Variable`, `Function`.
  - pass/context objects: `Gogo`, `Traverse`, `Statement_inserter`, `Translate_context`, `Ast_dump_context`, `Export_function_body`, `Import_function_body`.
  - backend abstractions: `Bstatement`, `Bexpression`, `Bvariable`.

- Standard/container dependencies visible in declarations
  - `std::vector` is used for clause storage and backend case lists.
  - `std::string` is used by thunk construction helpers.
  - `Unordered_set_hash(...)` appears in `Case_clauses` for duplicate constant-case tracking, implying dependence on the project’s unordered-set utility macros/templates.

## Integration Points

- Parser integration
  - Factory methods and clause container `add(...)` methods are structured for parser output assembly.
  - Comments repeatedly state that clause lists are “built by the parser.”

- Semantic analysis
  - `determine_types`, `check_types`, and assignment/type-guard helpers integrate with the frontend’s type system and constant handling.

- Lowering pipeline
  - `Statement_inserter` and `Block` parameters show that lowering may synthesize and inject extra statements around the current node.
  - Loop, switch, select, and thunk classes are explicit lowering hubs for desugaring high-level Go constructs.

- Export/import pipeline
  - `export_statement`, `import_statement`, and multiple subclass `do_import` methods connect statement nodes to serialized function-body data.

- Backend translation
  - `Translate_context` plus `Bstatement`/`Bexpression`/`Bvariable` show the transition from frontend AST to backend IR.
  - `Temporary_statement::get_backend_variable` indicates temporaries survive into backend storage allocation.

- Diagnostics and tooling
  - `report_error`, `set_is_error`, `make_error_statement`, and `dump_statement` tie statements into error recovery and AST inspection/debug output.

## Risks

- Lowering preconditions are strict
  - Several statement kinds cannot reach backend generation directly (`go_unreachable()` in `do_get_backend`), so phase ordering bugs would be severe.

- State-heavy synthesized nodes
  - `Temporary_statement` tracks escape, address-taken, assignment, and use-count metadata; missing updates could affect optimization, lifetime, or correctness.

- Control-flow complexity
  - `select`, `switch`, and range-lowering code paths encode nuanced Go semantics such as default handling, fallthrough, channel receive tuples, and per-type range behavior. These are likely regression-prone areas.

- Serialization surface
  - Import/export hooks exist on many statement types but not necessarily all high-cost nodes, so mismatches in what is considered inline-exportable could cause frontend incompatibilities.

- Implicit invariants
  - Methods such as `add_clauses`, `add_statements`, `set_case_index`, and label setters rely on single-assignment assertions. Incorrect reuse or re-lowering would likely fail at runtime.

## Test/Build Signals

- This header is declaration-heavy and signals multiple expected verification layers:
  - Build-time signal: successful compilation requires consistent definitions for every declared virtual method and helper across implementation files.
  - Semantic test signal: statement lowering/type-check tests should cover assignment forms, `go`/`defer`, labels/gotos, `if`, `for`, `range`, `switch`, `type switch`, `send`, and `select`.
  - Export/import signal: inline/export tests should exercise the `do_import`/`do_export_statement` paths for statement kinds with low `inlining_cost`.
  - Backend signal: end-to-end compiler tests should confirm all high-level statement forms are lowered before backend conversion, especially the classes whose direct backend hooks are unreachable by design.
