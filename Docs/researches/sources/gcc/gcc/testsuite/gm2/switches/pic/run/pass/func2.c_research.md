# Research: sources/gcc/gcc/testsuite/gm2/switches/pic/run/pass/func2.c

## Purpose
This C helper broadens the PIC test to cover static, public, nested, and external function references. It is designed to stress address-taking and indirect calls across multiple linkage styles.

## Important APIs/Data Structures
- External declaration `myexternfunc`.
- `mystaticfunc`, `mypublicfunc`, and nested `mynestedfunc` inside `mypublicfunc`.
- Static function pointer `p` used in `foo`.

## Control Flow
- `foo` assigns and calls `mystaticfunc` through `p`.
- It then assigns and calls exported `mypublicfunc` through `p`.
- Finally it assigns and calls external `myexternfunc` through `p`.
- `mypublicfunc` defines a nested function but does not call it, which still forces the compiler to parse nested-function support in this unit.

## Dependencies
- Requires an external definition of `myexternfunc` at link or harness time.
- Uses GNU C nested-function syntax, so it depends on GCC extensions rather than ISO C alone.

## Integration Points
- Exercises PIC relocation/codegen for multiple function symbol classes.
- Complements the simpler `func.c` case by covering public and imported symbols.

## Risks
- Nested functions are GCC-specific and can interact with trampolines or target restrictions.
- If `myexternfunc` is not supplied by the harness, failures will look like link errors rather than PIC regressions.
- Unused nested function `mynestedfunc` may be optimized away, so some intended codegen coverage depends on compiler behavior.

## Test/Build Signals
- Located in `pic/run/pass`, so the unit is expected to compile and integrate successfully under position-independent settings.
- Indirect calls across static/public/external symbols are the core backend signal.
