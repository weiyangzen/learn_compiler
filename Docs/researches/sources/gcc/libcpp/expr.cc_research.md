# Research: sources/gcc/libcpp/expr.cc

## Purpose

This file implements `libcpp`’s preprocessing-expression engine. It classifies numeric tokens, interprets integer and character constants, parses and evaluates `#if` expressions, supports `defined` and legacy assertion syntax, and reuses the same evaluator for `#embed` / `__has_embed` parameter expressions.

## Important APIs/Data Structures

- Expression stack model:
  - `struct op`: operator-stack entry holding the operator token, computed right-side value, source location, and operator type.
  - `optab[]`: precedence/associativity/operand-policy table for preprocessing operators.
- Numeric representation:
  - `cpp_num`: two-part integer value with `low`, `high`, `unsignedp`, and `overflow`.
  - helper routines such as `num_trim`, `num_positive`, `cpp_num_sign_extend`, `num_binary_op`, `num_div_op`, `num_mul`, `num_lshift`, `num_rshift`.
- Literal classification and interpretation APIs:
  - `cpp_classify_number`
  - `cpp_interpret_integer`
  - `cpp_interpret_float_suffix`
  - `cpp_interpret_int_suffix`
  - user-defined literal helpers for string/char token kinds
- Expression parser/evaluator APIs:
  - `_cpp_parse_expr`
  - `_cpp_expand_op_stack`
  - `_cpp_test_assertion`

## Control Flow

The file has two linked subsystems.

### 1. Token classification and value formation

- `cpp_classify_number` scans a preprocessing number token to determine:
  - radix: decimal, octal, hexadecimal, binary
  - category: integer, floating, invalid
  - suffix semantics: signedness, width, decimal-float/fixed-point/imaginary/user-defined-literal state
- It also emits mode-sensitive diagnostics for nonstandard or malformed forms such as:
  - bad digit separators
  - binary constants in older modes
  - hexadecimal floats
  - decimal floating suffixes
  - `wb`, `z`, imaginary, and fixed-point suffixes
- `cpp_interpret_integer` then converts an already-classified integer token into a `cpp_num`, performing base-aware accumulation, precision trimming, overflow tracking, and signedness adjustments.
- `eval_token` turns a preprocessor token into a `cpp_num`, handling:
  - numeric constants
  - character constants
  - identifiers
  - `defined`
  - legacy `#assert`-style tests

### 2. Operator-precedence expression evaluation

- `_cpp_parse_expr` is a bottom-up operator-precedence parser using `pfile->op_stack`.
- The loop alternates between:
  - lexing the next token with location
  - deciding whether it is a value, unary operator, binary operator, or syntax error
  - reducing higher-precedence operators already on the stack through `reduce`
  - pushing the new operator when appropriate
- `reduce` performs the actual semantic actions:
  - unary `+`, `-`, `!`, `~`
  - arithmetic `+`, `-`, `*`, `/`, `%`
  - shifts
  - comparisons and equality tests
  - bitwise operations
  - short-circuit-aware `&&`, `||`, and `?:`
  - comma handling with pedantic diagnostics
  - parenthesis matching
- `pfile->state.skip_eval` is used to emulate short-circuit behavior so that invalid operations on dead branches, such as division by zero, can be suppressed when required.
- In `#embed` mode (`state.in_directive == 3`), `_cpp_parse_expr` returns the low 64-bit operand value rather than boolean truth, and enforces additional constraints against negative or too-large results.

`parse_defined` is a special-case subparser inside this flow. It disables macro expansion around `defined`, validates optional parentheses, records controlling-macro candidates for multiple-include optimization, and warns when macro expansion produced the `defined` token in a portability-sensitive way.

## Dependencies

- Token and lexer services from `cpplib.h` / `internal.h`, including `cpp_token`, token kinds, `cpp_get_token`, `cpp_get_token_with_location`, and special-node lookups such as `n_defined`, `n_true`, and `n_false`.
- Diagnostic services from `errors.cc` via `cpp_error`, `cpp_warning_with_line`, `cpp_pedwarning_with_line`, and related wrappers.
- Macro-state queries through `_cpp_defined_macro_p`, `_cpp_maybe_notify_macro_use`, and `_cpp_mark_macro_used`.
- Character-literal interpretation through `cpp_interpret_charconst`.
- Reader option state for language mode, precision, pedantic policy, warning toggles, and extension gates.

## Integration Points

- `directives.cc` uses `_cpp_parse_expr` for `#if`/`#elif` and `#embed` parameter parsing, so directive behavior depends directly on this evaluator’s truthiness and diagnostics.
- Numeric-token classification utilities are general-purpose helpers that other lexer or parser paths can reuse when they need to understand literal suffixes or user-defined-literal token kinds.
- Multiple-include optimization is fed by `parse_defined` through `pfile->mi_ind_cmacro`, linking expression parsing back into header-guard detection.
- Assertion evaluation through `_cpp_test_assertion` keeps legacy `#assert`/`#unassert` support wired into conditional evaluation.

## Risks

- The evaluator is highly mode-dependent: C vs C++, traditional mode, C99/C23/C2Y/C++11/C++20/C++23/C++26 gates, and extension toggles all change classification and diagnostics.
- `cpp_num` arithmetic is hand-rolled two-word integer math. Shift, multiply, division, sign-extension, and overflow paths are easy places for subtle precision bugs.
- Short-circuit handling is simulated with `skip_eval`; if that bookkeeping drifts, diagnostics can appear on dead branches or disappear on live ones.
- `#embed` reuses the same parser but changes result semantics from boolean to bounded operand value, which increases the chance of cross-mode regressions.
- The parser assumes a valid operator-token universe. Unexpected token kinds fall into ICE or hard syntax-error paths quickly.

## Test/Build Signals

- High-value behavioral signals visible from the implementation:
  - numeric literal classification across radix, suffix, separator, and extension combinations
  - signed/unsigned overflow diagnostics
  - division-by-zero behavior on live vs short-circuited branches
  - `defined` with and without parentheses
  - ternary, comma, and parenthesis error recovery
  - `#embed` parameter parsing for negative, huge, or zero values
- Exported APIs such as `cpp_classify_number`, `cpp_interpret_integer`, `_cpp_parse_expr`, and `_cpp_expand_op_stack` are link-time integration signals for the rest of `libcpp`.
- Build signal: the file depends on precise integer-width assumptions (`PART_PRECISION`, `cpp_num_part`, `precision` option), so configuration choices from `config.h` and platform word size materially affect behavior.
