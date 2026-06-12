# Research: sources/gcc/gcc/testsuite/c-c++-common/Waddress-7.c

## Purpose
This test ensures `#pragma GCC diagnostic ignored "-Waddress"` suppresses `-Waddress` warnings both for static initialization and for local expressions using the address of an object.

## Important APIs/data structures
- In C mode, `bool` is defined as `_Bool`.
- `#pragma GCC diagnostic ignored "-Waddress"` is the key mechanism under test.
- Global `int s;` and global `bool e = &s;` create a file-scope initialization case, while `main` repeats the pattern in block scope.

## Control flow
`main` initializes a local `bool e1 = &s`, conditionally sets `error = 1` if `!e1`, and returns `error`. The runtime flow is incidental; the real test is that both global and local address-to-bool conversions do not emit the ignored warning.

## Dependencies
The file depends on GCC pragma handling and `-Waddress` diagnostic control. No headers or libraries are required.

## Integration points
This test ties the warning engine to pragma-based diagnostic state management. It complements the other `Waddress` files by checking suppression infrastructure rather than warning inference logic.

## Risks
Diagnostic state handling can differ between parser phases and scopes, so global initializers and function bodies can regress independently. This test is aimed at catching exactly that kind of inconsistency.

## Test/build signals
The compile succeeds only if the `dg-bogus` assertion on `s` holds and no `-Waddress` diagnostics appear despite the address conversions. Runtime execution is irrelevant.
