# Research: sources/gcc/gcc/go/gofrontend/parse.cc

## Purpose
`parse.cc` implements the Go frontend parser for gccgo. It consumes tokens from `Lex`, recognizes Go declarations, types, expressions, and statements, and incrementally builds frontend IR through `Gogo`, `Type`, `Expression`, `Statement`, and `Block` objects. In practice this file is the main bridge between lexical tokens and the compiler's semantic/IR layer.

## Important APIs/Data Structures
- `Parse`: central parser class instantiated with `Lex*` and `Gogo*`.
- `Parse::Range_clause`: temporary parse product for `for range`, carrying index/value targets and the ranged expression.
- `Parse::Type_switch`: temporary parse product for type-switch guards, including optional bound variable name and asserted expression.
- `Parse::Enclosing_var` and `Enclosing_vars`: track variables captured from outer functions for closure construction.
- Token helpers: `peek_token`, `advance_token`, `unget_token`, `location`.
- Grammar entrypoints: `program`, `declaration`, `statement`, `expression`, `type`, `function_decl`, `for_stat`, `switch_stat`, `select_stat`.
- Variable initialization helpers: `init_vars`, `init_vars_from_call`, `init_vars_from_map`, `init_vars_from_receive`, `init_vars_from_type_guard`, `init_var`, `finish_init_vars`.
- Closure helpers: `enclosing_var_reference`, `function_lit`, `create_closure`.
- Control-transfer stacks: `Bc_stack`, `push_break_statement`, `push_continue_statement`, `find_bc_statement`.

## Control Flow
- Parsing starts in `program()`: it requires a package clause, then loops through imports and top-level declarations, enforcing semicolon/newline boundaries and using `skip_past_error` for recovery.
- Grammar routines are mostly recursive-descent. `type()` dispatches to array/map/struct/pointer/channel/interface parsing, while `expression()` and `unary_expr()` handle precedence and expression forms.
- Declarations flow through `declaration()` into `const_decl`, `type_decl`, `var_decl`, or `function_decl`; grouped declarations reuse `decl()` and `list()`.
- Variable declarations are normalized through `init_vars()`, which first checks for tuple-producing RHS forms such as calls, map lookups, receives, and type guards before falling back to one-by-one initialization.
- Statement parsing routes through `statement()` and `simple_stat()`, which distinguish declarations, labeled statements, sends, assignments, increment/decrement, short declarations, and expression statements.
- Compound control flow creates nested frontend blocks with `gogo_->start_block()` / `finish_block()`: `if_stat`, `switch_stat`, `select_stat`, and `for_stat` all parse optional leading simple statements, build IR nodes, then attach body blocks.
- `switch_stat()` first disambiguates expression-switch vs. type-switch by parsing a tentative simple statement and/or type-switch guard, then delegates to `expr_switch_body()` or `type_switch_body()`.
- `for_stat()` distinguishes plain conditions, classic `for init; cond; post`, and `range` clauses, storing range metadata in `Range_clause` until it can build either `For_statement` or `For_range_statement`.
- Function literals temporarily swap out `enclosing_vars_`, parse the nested function body, and then call `create_closure()` to build a heap-allocated closure object when outer variables were captured.
- Error handling is local and permissive: many routines emit `go_error_at`, mark locals used to suppress follow-on diagnostics, and scan forward to semicolons/braces to resume parsing.

## Dependencies
- `lex.h`: token stream, directives/pragmas, embed metadata, and external/assembly name hooks.
- `gogo.h`: symbol tables, package/import handling, block/function lifecycle, variable declarations, labels, and statement insertion.
- `types.h`: all frontend type construction and lookup.
- `expressions.h`: AST/IR expressions including calls, receives, indices, type guards, composites, and closure references.
- `statements.h`: statement node factories for assignments, sends, loops, switches, returns, labels, goto, go/defer, and temporaries.
- `go-diagnostics.h`: error and warning reporting.
- `go-system.h`: common frontend support/macros.

## Integration Points
- `Parse` assumes `Lex` already tokenizes Go source and encodes newline-as-semicolon behavior; parser diagnostics often rely on exact token locations from the lexer.
- Most parse routines immediately emit semantic IR through `Gogo` rather than building a standalone parse tree, so parser behavior is tightly coupled to symbol resolution and scope management.
- Closure capture integrates with function objects via `current_function()`, `closure_var()`, and `add_closure_field()`.
- Global variable initialization integrates with dependency ordering through `record_var_depends_on()` and preinit statements on `Variable` objects.
- Directives and `go:embed` support are validated here but stored/consumed via lexer and `Variable` state, making this file the policy gate for placement rules.
- Import parsing is thin and delegates actual package loading/linkage decisions to `gogo_->import_package(...)`.

## Risks
- `parse.cc` mixes parsing, semantic checks, scope management, and IR construction in one large file, so small edits can alter semantics in non-obvious ways.
- Tuple initialization and short-declaration paths have special handling for calls, map lookups, receives, type assertions, sinks, and global scope; regressions here can silently break Go assignment semantics.
- Closure capture relies on `Enclosing_var` ordering and manual field index bookkeeping; mistakes can misbind captured variables.
- Error recovery is heuristic. Changes near semicolon handling, newline diagnostics, or `skip_past_error()` can cascade into misleading downstream errors.
- Type-switch and select parsing contain several disambiguation paths based on tentative parsing and token pushback; these are brittle around grammar edge cases.
- `go:embed` and pragma validation is enforced here, so parser changes can accidentally relax or over-restrict frontend directives.

## Test/Build Signals
- No tests are embedded in this file.
- Build signals come from successful compilation of the gccgo frontend and any parser/semantic tests that exercise declarations, closures, switches, selects, range loops, and directives.
- High-value regression signals would include Go conformance-style cases for `:=` redeclaration rules, tuple assignments, labeled break/continue, type switches with implicit vars, composite literals with omitted inner types, and `go:embed` placement errors.
