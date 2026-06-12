# Research: sources/gcc/gcc/cobol/genapi.h

## Purpose
`genapi.h` is the parser-facing contract for the COBOL front end's code generation layer. It exposes the compile-time entry points that the parser calls after recognizing COBOL constructs, covering program/file lifecycle, arithmetic, control flow, data movement, I/O, intrinsics, exception handling, and statement bookkeeping. The header does not implement behavior; its value is in defining the breadth and shape of the generator API that other translation units must honor.

## Important APIs/Data Structures
- `refer_type_t` distinguishes source versus destination reference intent.
- File and program lifecycle APIs include `parser_enter_file`, `parser_leave_file`, `parser_enter_program`, `parser_leave_program`, `parser_division`, and `parser_end_program`.
- Arithmetic APIs are split between statement-level forms such as `parser_add`, `parser_subtract`, `parser_multiply`, `parser_divide`, `parser_op`, and expression-like convenience overloads taking individual `cbl_refer_t` operands.
- Control-flow APIs include `parser_if`, `parser_else`, `parser_fi`, paragraph/section entry and exit helpers, `parser_perform*`, `parser_goto`, `parser_alter`, and exit helpers.
- Data movement and initialization APIs include `parser_assign`, `parser_move`, `parser_initialize`, `parser_initialize_table`, `parser_set_pointers`, and `parser_symbol_add`.
- I/O and runtime integration APIs include `parser_display*`, `parser_accept*`, `parser_file_*`, `parser_sort`, `parser_file_sort`, `parser_file_merge`, `parser_call`, `parser_entry`, and `register_main_switch`.
- Exception and statement tracking APIs include `parser_exception_raise`, `parser_call_exception*`, `parser_push_exception`, `parser_pop_exception`, `parser_statement_begin`, `parser_statement_end`, `parser_compile_ecs`, and `parser_compile_dcls`.
- Header-local data structures are minimal; the conditional compilation block defines `cbl_conditional_t`, which packages a target field, two references, and an operator for search-condition support.

## Control Flow
The header suggests a layered control flow. The parser enters a file/program context, emits generator calls as it reduces statements, and closes scopes with matching leave/end calls. Many APIs are clearly structured around paired phases: `parser_xml_on_exception`/`parser_xml_end`, `parser_file_delete_on_exception`/`parser_file_delete_end`, `parser_return_start`/`parser_return_finish`, `parser_statement_begin`/`parser_statement_end`. Arithmetic APIs also show explicit error-path plumbing via `error`, `not_error`, and optional `compute_error` parameters, implying callers can request generated branches around size or compute exceptions. Overloads for simple arithmetic expressions indicate some parser code can delegate statement expansion without assembling array operands manually.

## Dependencies
The declarations depend heavily on front-end types defined elsewhere: `tree`, `cbl_refer_t`, `cbl_field_t`, `cbl_label_t`, `cbl_file_t`, `cbl_num_result_t`, `cbl_perform_tgt_t`, `cbl_ffi_arg_t`, `cbl_alphabet_t`, `cbl_key_t`, `ec_type_t`, and multiple enums such as `cbl_round_t`, `relop_t`, `logop_t`, `bitop_t`, `classify_t`, and `convert_type_t`. That makes this header an aggregation point over the COBOL semantic model, GCC tree types, and libgcobol-facing concepts.

## Integration Points
- Parser actions are the primary caller set; the naming convention makes this explicit.
- Implementations are distributed across generator modules such as `genmath.cc` for arithmetic and `gengen.*` for lower-level GCC GENERIC construction.
- The API bridges parser semantics to runtime helpers like file operations, intrinsic functions, and exception state machinery.
- The presence of `tree` return values for a few helpers such as `parser_cast_long`, `file_static_variable`, `parser_compile_ecs`, and `parser_compile_dcls` shows selective exposure of GCC GENERIC nodes back to higher layers.

## Risks
- The interface is very broad, with more than a hundred declarations. That increases coupling and makes accidental contract drift between declarations and implementations likely.
- Many APIs rely on raw pointers, arrays plus counts, and optional labels. Mismatched lifetimes, counts, or null-handling bugs would not be visible at the type level.
- Overloaded arithmetic entry points can obscure which path initializes error handling or result metadata.
- Because this header centralizes parser-generator integration, any incompatible change can cascade widely through the COBOL front end.

## Test/Build Signals
- The file is a pure interface header with a conventional include guard and no executable logic, so direct test signals are absent.
- Build success for this file mainly means declaration consistency: implementations must match signatures, and all dependent type declarations must be visible before inclusion.
- The explicit pairing patterns and optional error-label parameters imply downstream tests should cover both straight-line generation and exception-enabled generation paths, even though those tests live outside this header.
