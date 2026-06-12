# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/fd-mktemp-family.c

## Purpose
This file is a GCC analyzer testsuite input focused on file-descriptor and socket state-machine tracking, including access mode, protocol phase, and leak behavior. It encodes the scenario through `test_mkstemp_leak_no_lhs`, `test_mkostemp_leak_no_lhs`, `test_mkstemps_leak_no_lhs`, `test_mkostemps_leak_no_lhs`, `test_mkstemp_leak_unchecked`, `test_mkostemp_leak_unchecked`, plus 10 more function(s). The expected signal is expressed through diagnostics such as `"leak of file descriptor"`; `"leak of file descriptor"`; `"leak of file descriptor"`; `"leak of file descriptor"`; `"leak of file descriptor 'fd'"`.

## Important APIs/Data Structures
Defined functions: `test_mkstemp_leak_no_lhs`, `test_mkostemp_leak_no_lhs`, `test_mkstemps_leak_no_lhs`, `test_mkostemps_leak_no_lhs`, `test_mkstemp_leak_unchecked`, `test_mkostemp_leak_unchecked`, `test_mkstemps_leak_unchecked`, `test_mkostemps_leak_unchecked`, `test_mkstemp_leak_checked`, `test_mkostemp_leak_checked`, `test_mkstemps_leak_checked`, `test_mkostemps_leak_checked`, and 4 more. Notable called APIs/builtins: `mkostemp`, `mkostemps`, `mkstemp`, `mkstemps`, `__analyzer_eval`, `close`. Analyzer-only hooks: `__analyzer_eval`.

## Control Flow
The scenario is split across 16 defined functions, led by `test_mkstemp_leak_no_lhs`, `test_mkostemp_leak_no_lhs`, `test_mkstemps_leak_no_lhs`, `test_mkostemps_leak_no_lhs`, `test_mkstemp_leak_unchecked`, `test_mkostemp_leak_unchecked`, `test_mkstemps_leak_unchecked`, `test_mkostemps_leak_unchecked`, plus 8 more helpers. Control flow uses 8 `if` constructs to force distinct analyzer states. Resource-release calls are intentionally placed on only some paths so the analyzer must distinguish safe and leaking executions.

## Dependencies
Includes: `stdlib.h`, `fcntl.h`, `unistd.h`, `errno.h`, `analyzer-decls.h`. Quoted local/test headers are part of the file contract: `analyzer-decls.h`. Build behavior depends on explicit options: `"-Wno-analyzer-null-argument"`.

## Integration Points
Analyzer intrinsics in use: `__analyzer_eval`. DejaGnu expectations are attached inline through `dg-warning`, `dg-message` directives. `analyzer-decls.h` supplies test-only analyzer hooks used to assert facts or dump internal state. The file exercises library summary integration instead of purely local symbolic execution.

## Risks
Primary regression risk is loss of precision around resource leak, which would show up as missing warnings, changed note paths, or new false positives. Library summary drift would directly affect the expected analyzer state transitions.

## Test/Build Signals
dg-additional-options: `"-Wno-analyzer-null-argument"`. dg-warning: `"leak of file descriptor"`; `"leak of file descriptor"`; `"leak of file descriptor"`; `"leak of file descriptor"`; `"leak of file descriptor 'fd'"`. dg-message: `"opened here"`; `"opened here"`; `"opened here"`; `"opened here"`.
