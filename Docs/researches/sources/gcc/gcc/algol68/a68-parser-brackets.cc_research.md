# Research: sources/gcc/gcc/algol68/a68-parser-brackets.cc

## Purpose
This file performs an early recursive-descent bracket and keyword nesting check over the linear token list before deeper parsing. It ensures pairs such as `BEGIN/END`, `(/)`, `[/]`, `IF/FI`, `CASE/ESAC`, and `DO/OD` are properly nested so later parser phases start from a stable token stream.

## Important APIs/data structures
- `a68_check_parenthesis(NODE_T *top)` is the public driver.
- `bracket_check_parse(NODE_T *top, NODE_T *p)` recursively walks the flat phrase, descending when it sees an opener and returning when it sees a closer.
- `bracket_check_diagnose(NODE_T *p)` rescans a phrase to compute imbalance counts for multiple bracket families.
- `bracket_check_error(...)` appends human-readable “missing matching …” fragments into `A68(edit_line)`.
- Operates on `NODE_T` lists and parser-global jump buffer `A68_PARSER(top_down_crash_exit)`.

## Control flow
- `a68_check_parenthesis` wraps the parse in `setjmp`. If the recursive pass returns a stray closer at top level, it emits a generic incorrect-nesting error.
- `bracket_check_parse` scans left to right. For each opener token it chooses the matching closer, recursively parses the remainder, and verifies that the returned token is the expected closer.
- If recursion reaches end-of-input before finding a closer, it calls `bracket_check_diagnose` on the full phrase and emits an error at the opener.
- If recursion returns the wrong closer, it diagnoses at the unexpected token and aborts via `longjmp`.
- `bracket_check_diagnose` is a secondary full scan that counts imbalances for begin/end, open/close, format delimiters, subscripts, and clause delimiters to generate more useful diagnostics than a single-token mismatch would provide.

## Dependencies
- Includes `a68.h` and `a68-pretty-print.h`.
- Uses `a68_strop_keyword` so diagnostics respect the active stropping regime.
- Depends on global parser state (`A68(edit_line)`, jump buffer) and node attribute macros such as `ATTRIBUTE`, `FORWARD`, and `IS`.

## Integration points
- Runs before the heavier top-down and bottom-up parser logic and acts as a gatekeeper for structurally sane token nesting.
- Its diagnostics improve user-facing parse errors by pointing near the offending token family instead of allowing later reductions to fail unpredictably.

## Risks
- The checker only verifies nesting/ pairing, not grammatical validity, so balanced but syntactically wrong phrases still proceed downstream.
- It operates on a linear token list, so any future token kind introducing bracket-like nesting must be added in both the recursive matcher and imbalance diagnosis.
- Error reporting uses a shared editable buffer `A68(edit_line)`, which is simple but globally stateful.

## Test/build signals
- Build signal is straightforward compilation with parser jump-buffer support and attribute definitions present.
- Functional signals are early, localized diagnostics for missing `END`, `FI`, `]`, and similar closers.
- Useful regression cases would cover nested mixed delimiters, wrong closer kinds, unmatched top-level closers, format delimiters, and stropping-sensitive keyword spellings in diagnostics.
