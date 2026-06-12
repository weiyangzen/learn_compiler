# Research: sources/gcc/gcc/testsuite/jit.dg/test-cast.c

## Purpose
This runtime testcase checks ordinary numeric cast construction in libgccjit by chaining `int -> long -> char` and returning the final value.

## Important APIs/Data Structures
- Generated function `my_casts(int x)`.
- Uses nested `gcc_jit_context_new_cast` calls.
- `verify_code` resolves the symbol, executes it, and confirms the returned character value.

## Control Flow
- `create_code` builds a single-block function whose return expression is the nested cast of parameter `x`.
- `verify_code` invokes `my_casts(10)`, logs the returned value with `note`, and checks equality to `10`.

## Dependencies
- Depends on libgccjit cast construction and `harness.h`.
- Uses no external runtime symbols beyond the harness/reporting layer.

## Integration Points
- Serves as the simple value-conversion counterpart to `test-bitcast.c`.
- Useful as a baseline for scalar cast lowering across integer widths.

## Risks
- The test covers only a non-overflowing small value, so it does not probe truncation or sign-extension corner cases deeply.
- Return-type mismatch bugs can be subtle if only small values are used.

## Test/Build Signals
- Runtime equality of the returned value is the pass signal.
- Symbol lookup and non-null result are also checked explicitly.
