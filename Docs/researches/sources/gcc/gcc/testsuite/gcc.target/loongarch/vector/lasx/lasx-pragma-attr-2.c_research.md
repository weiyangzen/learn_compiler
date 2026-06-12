# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-pragma-attr-2.c

## Purpose
This negative test is the pragma-based counterpart to `lasx-func-attr-2.c`. It verifies that `#pragma GCC target ("no-lasx")` disables LASX builtin use for following functions.

## Important APIs/Data Structures
- `v8i32` is the only custom vector type.
- External variables `a`, `b`, and `c` are used by `test()`.
- The builtin under test is `__builtin_lasx_xvadd_w`.

## Control Flow
The file-level flow is:
1. Compile the translation unit with `-mlasx`.
2. Apply `#pragma GCC target ("no-lasx")`.
3. Parse `test()` under the pragma-controlled option state.
4. Reject the LASX builtin call with the expected diagnostic.

## Dependencies
- GCC pragma target machinery.
- LoongArch builtin availability checking.
- Testsuite `dg-error` support.

## Integration Points
- Ensures pragma-based target state changes reach semantic analysis of builtins.
- Complements the function-attribute test so both user-facing override mechanisms are covered.

## Risks
- Like the attribute variant, this is diagnostic-sensitive.
- It does not prove code generation behavior; it only proves the builtin is blocked when LASX is disabled.

## Test/Build Signals
- Compile-only negative test under `-O2 -mlasx`.
- Success means the compiler emits the expected “not enabled” error for `__builtin_lasx_xvadd_w`.
