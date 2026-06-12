# Research: sources/gcc/gcc/cobol/show_parse.h

## Purpose
`show_parse.h` is a macro-heavy instrumentation header for compile-time parser tracing and emitted run-time tracing. It gives parser and code-generation code a uniform way to log entry/exit, inspect fields/references/labels, guard against syntax-only mode, and inject low-level analysis breadcrumbs into generated assembler output when analyzer support is enabled.

## Important APIs and Data Structures
- Global controls:
  - `bSHOW_PARSE`, `show_parse_sol`, `show_parse_indent` drive compile-time stderr tracing.
  - `bTRACE1`, `trace_handle`, `trace_indent`, `cursor_at_sol` drive generated run-time trace output.
- Syntax-only guards:
  - `RETURN_IF_PARSE_ONLY`
  - `RETURN_XX_PARSE_ONLY(XX)`
  - `SHOW_PARSE`, `SHOW_IF_PARSE(XX)`, `SHOW_PARSE1`
  These allow callers to invoke codegen-oriented helpers unconditionally while becoming no-ops in syntax-only mode.
- Compile-time trace macros:
  - `SHOW_PARSE_HEADER`, `SHOW_PARSE_END`, `SHOW_PARSE_TEXT`, `SHOW_PARSE_INDENT`, `SHOW_PARSE_TEXT_AB`
  - `SHOW_PARSE_FIELD`, `SHOW_PARSE_REF`, `SHOW_PARSE_LABEL`, `SHOW_PARSE_LABEL_OK`
  These format internal parser data to `stderr`, including literal content and field type details.
- Run-time trace macros:
  - `TRACE1_HEADER`, `TRACE1_INDENT`, `TRACE1_END`, `TRACE1_TEXT`, `TRACE1_TEXT_ABC`
  - `TRACE1_FIELD_VALUE`, `TRACE1_REFER_VALUE`
  - `TRACE1_FIELD_INFO`, `TRACE1_REFER_INFO`
  - `TRACE1_FIELD`, `TRACE1_REFER`, `TRACE1_LABEL`
  These emit Generic-tree based printing code via helpers like `gg_fprintf`, `gg_assign`, and `member(...)`.
- Validation macros:
  - `CHECK_FIELD`, `CHECK_FIELD2`, `CHECK_LABEL`
  They convert invalid instrumentation inputs into `cbl_internal_error()` failures rather than silent null dereferences.
- `ANALYZE` class plus `Analyze()` macro:
  - Under `INCORPORATE_ANALYZER`, it emits assembler comments on function enter/exit/custom messages when the `Analyze` environment variable is present.
  - Otherwise it compiles to a no-op RAII shell to preserve callsites.

## Control Flow
This header does not own program flow directly; it shapes caller flow through macros:
- Parser code typically wraps debug output in `SHOW_PARSE { ... }`, which first exits early in syntax-only mode, then conditionally emits text when `bSHOW_PARSE` is enabled.
- Code-generation tracing uses `TRACE1` and related macros to synthesize run-time output into generated code rather than printing immediately.
- Field/reference trace macros branch on field types to choose string-style vs bracketed display and guard null `data` pointers with generated `IF/ELSE/ENDIF` tree constructs.
- `CHECK_FIELD` and related macros are intended to follow tracing so static-analysis complaints are suppressed while preserving hard failures on bad inputs.
- `ANALYZE` uses constructor/destructor sequencing to automatically emit paired enter/exit messages for a scope.

## Dependencies
- Front-end globals and helpers: `mode_syntax_only()`, `CURRENT_LINE_NUMBER`, `cbl_internal_error`, `cbl_field_type_str`.
- Code-generation helpers from the Generic/GCC layer: `tree`, `gg_fprintf`, `gg_assign`, `gg_cast`, `gg_define_int`, `gg_increment`, `gg_insert_into_assembler`, `build_int_cst_type`, `integer_zero_node`, `IF`, `ELSE`, `ENDIF`, `WHILE`, `WEND`.
- COBOL semantic structures: `cbl_field_t`, `cbl_refer_t`, label objects with `name` and `type_str()`.
- Display helpers: `parser_display_internal_field`, `parser_display_internal`, `__gg__iconverter`.
- Struct field access helpers from `structs.cc`/`structs.h`: `member(...)`.
- Standard I/O for compile-time trace side effects: `fprintf(stderr, ...)`, `snprintf`, `strlen`.

## Integration Points
- Included broadly by parser/codegen code that needs uniform introspection without hand-written debug paths.
- Bridges semantic objects (`cbl_field_t`, `cbl_refer_t`, labels) and GCC tree codegen helpers, especially through `TRACE1_*` macros that read runtime structure members by name.
- Depends on `structs` helper overloads to generate tree-level member references like `"data"`, `"attr"`, `"capacity"`, and `"offset"`.
- The analyzer mode integrates with assembler output, providing a lightweight execution breadcrumb stream without changing functional behavior.

## Risks
- Heavy macro expansion makes callsite behavior non-obvious and can hide control-flow effects such as early `return`.
- Many macros evaluate arguments multiple times or assume specific object shapes; side-effectful arguments would be unsafe.
- Compile-time and generated run-time tracing are tightly coupled to exact field layouts and helper APIs; changes in `cbl_field_t` or its runtime struct analogs can silently break trace fidelity.
- `TRACE1_REFER_INFO` contains dense formatting logic around subscripts and refmods; this is easy to regress and hard to test by inspection alone.
- Null-safety is partly delegated to convention (`CHECK_FIELD` after tracing); omitting those macros can leave instrumentation-only paths crash-prone.

## Test/Build Signals
- Build signals: this header must compile both with and without `INCORPORATE_ANALYZER`, and with GCC diagnostic pragmas in effect.
- The presence of many Generic-tree helper macros means build breakage is likely if codegen APIs change names or signatures.
- Useful tests include syntax-only compilations to confirm `RETURN_IF_PARSE_ONLY` short-circuits, debug builds with `bSHOW_PARSE` enabled, and generated-program execution with `bTRACE1`/`trace_handle` configured.
- Analyzer coverage should verify that `Analyze()` emits paired enter/exit markers only when the environment variable is set and syntax-only mode is off.
