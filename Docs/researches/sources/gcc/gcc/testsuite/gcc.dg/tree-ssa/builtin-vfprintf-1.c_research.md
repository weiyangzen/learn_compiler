# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/builtin-vfprintf-1.c

## Purpose
Confirms that trivial `vfprintf` calls with literal formats fold to cheaper output primitives like `fwrite` and `fputc`.

## Important APIs/data structures
Local entry points are vfprintf, test.

## Control flow
Each test function sequences literal-format calls with volatile stores between them so the optimized dump can prove which calls collapsed to simpler output routines and which ones stayed as formatting calls. Observed control-flow markers in the source: 0 `if`, 0 `for`, 0 `while`, and 0 `return`.

## Dependencies
`dg-do` modes: compile direct includes: <stdarg.h> compiler options: -O2 -fdump-tree-optimized

## Integration points
The file integrates with the GCC testsuite through DejaGnu directives embedded beside the code, so diagnostics or dump patterns are part of the source contract rather than external harness logic. Final pass hooks scan dumps for: scan-tree-dump "vi0.*fwrite.*\"hello\".*1, 5, fp.*vi1" "optimized", scan-tree-dump "vi1.*fwrite.*\"hello\\\\n\".*1, 6, fp.*vi2" "optimized", scan-tree-dump "vi2.*fputc.*fp.*vi3" "optimized", scan-tree-dump "vi3 ={v, and 3 more

## Risks
A regression here means GCC rewrites a formatting call too aggressively or not aggressively enough, changing library call selection around file output.

## Test/build signals
Modes: compile. Options: -O2 -fdump-tree-optimized. Dump checks: scan-tree-dump "vi0.*fwrite.*\"hello\".*1, 5, fp.*vi1" "optimized", scan-tree-dump "vi1.*fwrite.*\"hello\\\\n\".*1, 6, fp.*vi2" "optimized", scan-tree-dump "vi2.*fputc.*fp.*vi3" "optimized", scan-tree-dump "vi3 ={v, and 3 more.
