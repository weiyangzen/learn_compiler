# Research: sources/gcc/gcc/cp/error.cc

## Purpose
`error.cc` is the C++ front end's diagnostic formatting and pretty-printing implementation. It converts GCC C++ `tree` nodes into user-facing strings, installs C++-specific diagnostic hooks, and enriches diagnostics with instantiation, constexpr, and constraint-satisfaction context.

## Important APIs/Data Structures
- `cxx_pretty_printer actual_pretty_printer` and `cxx_pp`: the frontend-specific pretty printer used for tree-to-string conversion.
- `deferred_printed_type` and `cxx_format_postprocessor`: defer `%H`/`%I` type-diff rendering until both peer types are available, enabling colorized and elided template comparisons.
- `erroneous_templates_t *erroneous_templates`: records templates that had parse-time errors so later instantiation can force a hard diagnostic.
- Stringification entry points: `type_as_string`, `expr_as_string`, `decl_as_string`, `decl_to_string`, `type_to_string`, `expr_to_string`, `subst_to_string`, `eh_spec_to_string`.
- Diagnostic integration hooks: `cxx_initialize_diagnostics`, `cp_adjust_diagnostic_info`, `cp_diagnostic_text_starter`, `cp_print_error_function`, `cp_printer`.
- Tree dump helpers: `dump_type`, `dump_decl`, `dump_function_decl`, `dump_expr`, `dump_template_argument_list`, `dump_scope`, `dump_exception_spec`.
- Context printers: `print_instantiation_full_context`, `print_instantiation_partial_context`, `maybe_print_constexpr_context`, `maybe_print_constraint_context`.

## Control Flow
- `cxx_initialize_diagnostics` replaces the generic printer in the global diagnostics context with a `cxx_pretty_printer`, installs `cp_printer` as the format decoder, and registers `cp_adjust_diagnostic_info`.
- When a diagnostic is emitted inside template parsing, `cp_adjust_diagnostic_info` rewrites hard errors under `-Wtemplate-body`, optionally downgrades them in permissive mode, and records the first template error location in `erroneous_templates`.
- Text emission begins in `cp_diagnostic_text_starter`, which prints module information, current function context, then appends instantiation, constexpr, and constraint context before the main message.
- Tree rendering flows through `cp_printer`, which interprets C++-specific `%` formats and delegates to string builders. `%H` and `%I` do not print immediately; they stage `deferred_printed_type` state for the postprocessor.
- `cxx_format_postprocessor::handle` resolves deferred peer types after format tokenization, either rendering normal type strings or computing template-aware comparisons with optional tree-form diffs.
- `dump_expr`, `dump_type`, and related helpers recursively traverse GCC tree nodes, special-casing C++ constructs such as member calls, lambdas, templates, concepts, coroutines, reflection nodes, and internal compiler-only expressions.
- Higher-level helpers like `qualified_name_lookup_error` compose diagnostics with fix-it hints and candidate reporting, reusing the pretty-printer output.

## Dependencies
- Core frontend IR and state: `cp-tree.h`, `stringpool.h`, `attribs.h`, `cp-name-hint.h`.
- Diagnostic infrastructure: `tree-diagnostic.h`, `diagnostics/color.h`, `diagnostics/text-sink.h`, `pretty-print-format-impl.h`.
- Pretty-print backends: `cxx-pretty-print.h`, `tree-pretty-print.h`, `tree-pretty-print-markup.h`, `gimple-pretty-print.h`.
- C-family helpers and hints: `c-family/c-objc.h`, `c-family/c-type-mismatch.h`.
- Runtime/context hooks: `langhooks-def.h`, `intl.h`, `ubsan.h`, `internal-fn.h`.

## Integration Points
- Serves as the C++ frontend adapter layer for GCC's generic diagnostics engine.
- Consumes global parser/semantic state such as `current_function_decl`, `current_instantiation()`, `current_failed_constraint`, `modules_p()`, and dialect/diagnostic flags.
- Feeds user-facing strings to warnings and errors across the parser, semantic analyzer, template instantiator, and even middle-end diagnostics that reuse C++ decl/type formatting.
- Supports newer language features by recognizing their `tree_code`s in `dump_expr`, so diagnostics stay readable as front-end IR evolves.

## Risks
- The file explicitly notes it is non-reentrant; heavy reliance on global state (`cxx_pp`, template/constraint stacks, diagnostic globals) makes concurrent or nested use fragile.
- `dump_expr` and related giant switches must track many `tree_code`s; missing cases degrade output to generic placeholders or unsupported-tree formatting.
- `%H`/`%I` deferred formatting depends on phase ordering in the pretty-printer token pipeline, so changes in diagnostic formatting internals can silently break type-diff output.
- Error downgrading for template bodies relies on `erroneous_templates` bookkeeping; mistakes there can suppress required hard errors until much later.
- Template comparison output depends on shared template identity and default-argument elision heuristics; mismatches can make diagnostics misleading.

## Test/Build Signals
- `cxx_dump_pretty_printer` integrates with GCC dump phases via `dump_begin`/`dump_end`, indicating this file participates both in diagnostics and internal dumps.
- Warning emitters such as `maybe_warn_cpp0x`, `maybe_warn_variadic_templates`, and `pedwarn_cxx98` show this file is part of dialect-compatibility coverage.
- References to options like `-ftemplate-backtrace-limit`, `-fdiagnostics-show-template-tree`, `-Wtemplate-body`, and fix-it generation imply its behavior is exercised by GCC testsuite diagnostics baselines.
