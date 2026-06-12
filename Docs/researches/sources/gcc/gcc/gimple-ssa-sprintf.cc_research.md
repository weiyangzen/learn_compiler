# Research: sources/gcc/gcc/gimple-ssa-sprintf.cc

## Purpose

This file implements GCC's printf-return-value analysis pass for `sprintf`-like calls. It has two linked responsibilities: diagnose format-driven overflow or truncation opportunities early, and, when the result is provably safe and exact, fold the call's return value into constants or tighter ranges to enable later simplification.

## Important APIs/data structures

- Global analysis state:
  - `warn_level` selects `-Wformat-overflow` vs `-Wformat-truncation` behavior for the current call.
  - `target_to_host_charmap` plus `init_target_to_host_charmap`, `target_to_host`, and `target_strtowi` translate execution-charset format bytes into host-side parsing characters.
- Range carriers:
  - `result_range` stores `min`, `max`, `likely`, and `unlikely` byte counts.
  - `fmtresult` is the per-directive result object. Beyond the byte range it tracks argument bounds (`argmin`, `argmax`), overlap metadata (`dst_offset`), missing NUL termination (`nonstr`), exactness (`knownrange`), conversion failure potential (`mayfail`), and null-pointer arguments (`nullp`).
  - `format_result` is the whole-call accumulator. It keeps the total range, alias candidates for later `restrict` overlap diagnostics, and optimization gates such as `knownrange`, `posunder4k`, `floating`, and `warned`.
- Parsed format representation:
  - `directive` models one plain-text segment or conversion specification. It stores source span, argument number, flags bitmap, width/precision ranges, length modifier, specifier, extracted argument tree, and a function pointer `fmtfunc` to the matching analyzer.
  - `format_lengths` enumerates parsed length modifiers like `hh`, `l`, `ll`, `z`, `t`, and `j`.
  - `call_info` captures one GIMPLE call site's metadata: callee identity, builtin code, destination object origin/offset, format argument, object/bound sizes, argument indexing, and whether the call is bounded or write-free (`snprintf(..., 0, ...)` case).
- Core analyzers and helpers:
  - `get_int_range` and `adjust_range_for_overflow` derive SSA/value-range information for integer formatting.
  - `format_integer`, `format_floating`, `format_character`, `format_string`, `format_percent`, `format_none`, and `format_plain` compute per-directive byte ranges.
  - `get_string_length`, `get_origin_and_offset`, and `alias_offset` connect string-length and alias reasoning to GCC pointer and object-size analysis.
  - `parse_directive`, `format_directive`, `compute_format_length`, `maybe_warn`, and `maybe_warn_overlap` form the call-analysis pipeline.
  - `is_call_safe`, `try_substitute_return_value`, and `try_simplify_call` expose optimization outcomes.
- Entry point:
  - `handle_printf_call` recognizes supported builtins and user-declared `__attribute__((format(printf,...)))` callees, computes bounds, runs the analysis, emits diagnostics, and optionally rewrites the GIMPLE call.

## Control flow

`handle_printf_call` is the pass entry for one GIMPLE call. It first identifies supported builtin signatures or user `format(printf)` functions, computes where the format string and first variadic argument live, determines destination size from explicit bounds and/or object-size analysis, and rejects obvious null or unsupported cases.

If a constant format string is available, the function initializes `format_result` and enters `compute_format_length`. That loop walks the format string left to right, using `parse_directive` to turn either a literal slice or a `%` conversion into a `directive`. Parsing handles flags, positional arguments, `*` width/precision, width/precision range overflow warnings, length modifiers, and a dispatch to the appropriate `fmtfunc`. Unsupported or intentionally conservative cases such as `%p`, apostrophe grouping, or malformed/unknown directives stop further precise analysis.

For each parsed directive, `format_directive` calls the selected analyzer. The analyzers use GCC IR/value-range facts rather than runtime execution:
- `format_integer` reasons from constants, SSA ranges, promoted argument types, directive length modifiers, prefixes/sign flags, width, and precision.
- `format_floating` computes bounds from target floating formats and MPFR, including special handling for infinities/NaNs and conservative multibyte radix-point inflation.
- `format_string` derives string length ranges from `tree-ssa-strlen` facilities, applies `%s`/`%ls` precision and width rules, and records destination-alias offsets for later overlap diagnostics.
- `format_character` and the trivial handlers cover `%c`, `%lc`, `%%`, `%n`, and literal text.

`format_directive` merges the per-directive result into the running total, checks remaining destination space with `bytes_remaining`, emits overflow/truncation/INT_MAX diagnostics through `fmtwarn` and `fmtwarn_n`, and disables optimization when ranges become too imprecise, potentially failing, or exceed implementation assumptions such as the 4095-byte support floor.

After the full string is processed, `maybe_warn_overlap` revisits `%s` aliases against the final output range to diagnose `-Wrestrict` destination overlap. If analysis remained usable, `handle_printf_call` can then optimize: `try_substitute_return_value` replaces the call result with a constant or range info when the call is provably safe, and `try_simplify_call` asks existing folders to reduce safe `sprintf`/`snprintf` calls to simpler builtins.

## Dependencies

- GCC middle-end IR and pass infrastructure:
  - `gimple`, `tree`, SSA APIs, GIMPLE iterators, folding helpers, and diagnostics.
- Range and pointer/object reasoning:
  - `pointer_query`, `range_query`, VRP/range APIs, `tree-object-size`, `tree-ssa-strlen`, alias helpers, and object/reference extraction.
- Target and language hooks:
  - `lang_hooks.to_target_charset`, `init_target_chars`, target integer/size limits, `REAL_MODE_FORMAT`, and type nodes such as `integer_type_node` and `long_double_type_node`.
- Floating formatting backend:
  - MPFR via `realmpfr.h` and `mpfr_snprintf` for floating-width estimation.
- Diagnostic formatting infrastructure:
  - `format_string_diagnostic_t`, `substring_loc`, `warning_at`, `warning_n`, and `inform`.
- Builtin simplifiers:
  - `gimple_fold_builtin_sprintf` and `gimple_fold_builtin_snprintf`.

## Integration points

- This file plugs into GCC's GIMPLE optimization and warning pipeline through `handle_printf_call`, which another pass walker calls on candidate call statements.
- It bridges front-end style format knowledge with middle-end value analysis: parsed format directives are combined with SSA ranges, object-size facts, and strlen inference.
- It cooperates with GCC warning options:
  - `-Wformat-overflow`
  - `-Wformat-truncation`
  - `-Wrestrict`
  - `-Wstringop-overflow` suppression interactions for checked builtins
- It also feeds optimization stages by setting constant return values, attaching integer result ranges to LHS SSA names, and triggering builtin folding when safe.
- User-defined functions with `__attribute__((format(printf,...)))` participate in warning analysis, but builtin-specific simplification remains limited to recognized builtins.

## Risks

- The file is intentionally conservative in several places, so unsupported constructs like `%p`, locale grouping (`%'`), unknown directives, `va_list`-heavy cases, or imprecise wide-character behavior can terminate analysis early and reduce optimization opportunities.
- Warning quality depends on cross-subsystem precision. Regressions in object-size inference, range propagation, or `tree-ssa-strlen` can change both diagnostics and folding decisions.
- Floating analysis relies on MPFR behavior plus target floating metadata; differences in rounding, radix-point multibyte assumptions, or implementation-defined `printf` spellings for NaN/Inf can shift bounds.
- The global `warn_level` and many heuristic branches couple diagnostic wording and likely-range selection closely to warning-option level, which makes behavior subtle to change safely.
- Alias/overlap detection uses best-effort origin and offset recovery from trees and SSA defs. Complex pointer arithmetic or opaque references can degrade from certain to possible overlap or to no diagnosis.
- Return-value folding is guarded by undefined-behavior constraints, `INT_MAX` limits, and 4K support assumptions. Incorrect relaxation here would create miscompilations, not just warning noise.

## Test/build signals

- Build signals:
  - Successful compilation requires broad GCC middle-end headers plus MPFR support.
  - The file's many target/type hooks mean portability issues would surface at compile time when target nodes or builtin signatures drift.
- Runtime/analysis signals visible during GCC testing:
  - `dump_file` output logs parsed directives and computed min/likely/max/unlikely ranges, which is useful when validating pass behavior.
  - Warning-based tests should cover truncation, overflow, null destination/format, non-NUL-terminated `%s`, width/precision overflow, overlap diagnostics, and `INT_MAX`/4095-byte boundary cases.
  - Optimization tests should verify constant substitution for safe `sprintf`/`snprintf` results, range propagation for non-constant-but-bounded results, and simplification through builtin folding.
  - Negative tests are important for `%p`, wide-character conversions, floating directives under `-frounding-math`, and zero-sized bounded calls where the pass may remove or replace the call differently depending on whether the return value is used.
