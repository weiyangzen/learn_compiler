# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sibcall-5.c

## Purpose
This runtime ia32 test verifies that indirect sibling-call style dispatch respects `regparm` calling conventions for function pointers.

## Important APIs/Data Structures
The important APIs are the global function pointers `f` and `g`, annotated with `regparm(2)` and `regparm(3)`, and the concrete implementations `f1` and `g1` using matching attributes.

## Control Flow
`main` assigns `f1` to `f` and `g1` to `g`, then calls wrappers `foo` and `bar`. `foo` invokes `f(1,2)` and `bar` invokes `g(1,2,3)`. The return values are checked against scalar arithmetic expressions, and any mismatch aborts.

## Dependencies
It depends on ia32 support for `regparm` attributes, indirect call lowering, and standard `abort`.

## Integration Points
This test covers ABI correctness rather than assembly shape. It complements compile-only sibcall scans by validating that optimized indirect calls still pass register arguments correctly.

## Risks
Because it is runtime-only, it does not directly prove a sibling call was formed; it proves that the call path preserves the custom calling convention. The testcase is also ia32-specific.

## Test/Build Signals
Success requires correct execution on ia32 with no aborts under `-O2`.
