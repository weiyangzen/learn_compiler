# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/builtin-vprintf-1.c

## Purpose
Checks literal `vprintf` folding to `puts`, `putchar`, or empty-output elimination when no real formatting work remains.

## Important APIs/data structures
Local entry points are vprintf, test.

## Control flow
The control flow is a single ordered call chain separated by volatile stores, making it easy for the dump scan to tie each source call to a specific optimized output primitive or to an intentionally preserved `vprintf` call. Observed control-flow markers in the source: 0 `if`, 0 `for`, 0 `while`, and 0 `return`.

## Dependencies
`dg-do` modes: compile direct includes: <stdarg.h> compiler options: -O2 -fdump-tree-optimized

## Integration points
The file integrates with the GCC testsuite through DejaGnu directives embedded beside the code, so diagnostics or dump patterns are part of the source contract rather than external harness logic. Final pass hooks scan dumps for: scan-tree-dump "vi0.*vprintf.*\"hello\".*vi1" "optimized", scan-tree-dump "vi1.*puts.*\"hello\".*vi2" "optimized", scan-tree-dump "vi2.*putchar.*vi3" "optimized", scan-tree-dump "vi3 ={v, and 3 more

## Risks
The danger is misfolding literal `vprintf` calls into output helpers with different semantics, or failing to remove calls that should become trivial.

## Test/build signals
Modes: compile. Options: -O2 -fdump-tree-optimized. Dump checks: scan-tree-dump "vi0.*vprintf.*\"hello\".*vi1" "optimized", scan-tree-dump "vi1.*puts.*\"hello\".*vi2" "optimized", scan-tree-dump "vi2.*putchar.*vi3" "optimized", scan-tree-dump "vi3 ={v, and 3 more.
