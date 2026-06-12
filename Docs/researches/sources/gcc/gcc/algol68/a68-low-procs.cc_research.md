# Research: sources/gcc/gcc/algol68/a68-low-procs.cc

## Purpose
This file is the procedure-mode SKIP lowering shim. It gives the lowering layer one mode-specific rule for constructing a placeholder value for `PROC` modes.

## Important APIs/Data Structures
`a68_get_proc_skip_tree(MOID_T *m)` returns a GCC `tree` constant for a procedure-mode SKIP.
The function relies on `MOID_T` for the Algol 68 mode and `CTYPE(m)` for the GCC type to materialize.

## Control Flow
Control flow is trivial. The file exposes one function, and that function always returns `build_int_cst(CTYPE(m), 0)`.
The semantic rule is that SKIP for a procedure lowers to a null function pointer.

## Dependencies
The implementation depends on GCC tree-building helpers such as `build_int_cst`.
It depends on `a68.h` macros and declarations, especially `CTYPE`.

## Integration Points
`a68_low.cc` dispatches generic SKIP construction through `a68_get_skip_tree`, which calls this file for `PROC_SYMBOL` modes.
Any lowering path that needs a default-initialized procedure declaration inherits this null-pointer behavior.

## Risks
The implementation assumes every procedure-mode GCC type is representable as an integer constant zero, which is consistent with GCC null-pointer construction but still couples semantics to pointer representation conventions.
Because the file is so small, any future need for richer procedure SKIP semantics would require callers to change elsewhere; there is no local extension point beyond replacing this function.

## Test/Build Signals
The file has no local tests or assertions.
Build health is signaled indirectly by successful compilation of callers that initialize `PROC` declarations or compare against SKIP-derived values.

