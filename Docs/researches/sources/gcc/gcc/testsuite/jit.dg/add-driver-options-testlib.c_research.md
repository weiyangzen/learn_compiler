# Research: sources/gcc/gcc/testsuite/jit.dg/add-driver-options-testlib.c

## Purpose
This tiny support library provides an externally linkable function for the libgccjit driver-option test. It exists so the JIT context can add `-L`/`-l` options and resolve a symbol from a separately built test library.

## Important APIs/Data Structures
- Single exported function `callee_function` returning constant `1978`.
- No local state or headers.

## Control Flow
- `callee_function` returns immediately with a fixed integer.
- The real control flow is external: the JIT-generated caller in `test-add-driver-options.c` invokes this symbol.

## Dependencies
- Built as a companion library for `test-add-driver-options.c`.
- Depends on the test harness linking it into a library discoverable through the added driver options.

## Integration Points
- Serves as the imported symbol that proves `gcc_jit_context_add_driver_option` affects the final link step.
- The magic value `1978` is the verification target in the main testcase.

## Risks
- If built or named incorrectly, failures look like unresolved symbol or link-path issues rather than JIT IR problems.
- The file is intentionally trivial, so almost all behavior is harness-dependent.

## Test/Build Signals
- Success means the symbol can be reached from JIT-generated code after the context adds the extra driver options.
- The constant return value provides a simple runtime assertion.
