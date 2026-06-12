# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/fd-access-mode-target-headers.c

## Purpose
This file is a GCC analyzer testsuite input focused on file-descriptor and socket state-machine tracking, including access mode, protocol phase, and leak behavior. It encodes the scenario through `test_1`, `test_2`, `test_3`, `test_4`, `test_sm_fd_constants`. The expected signal is expressed through diagnostics such as `"'f' on closed file descriptor 'fd'"`; `"'g' on write-only file descriptor 'fd'"`; `"'h' on read-only file descriptor 'fd'"`; `"'ff' on possibly invalid file descriptor 'fd'"`; `"named constant 'O_ACCMODE' has value '\[0-9\]+'"`.

## Important APIs/Data Structures
Defined functions: `test_1`, `test_2`, `test_3`, `test_4`, `test_sm_fd_constants`. Notable called APIs/builtins: `f`, `fd_arg`, `open`, `close`, `g`, `fd_arg_read`, `h`, `fd_arg_write`, `ff`, `__analyzer_dump_named_constant`. Analyzer-only hooks: `__analyzer_dump_named_constant`.

## Control Flow
The scenario is split across 5 defined functions, led by `test_1`, `test_2`, `test_3`, `test_4`, `test_sm_fd_constants`. Control flow uses 2 `if` constructs to force distinct analyzer states. Resource-release calls are intentionally placed on only some paths so the analyzer must distinguish safe and leaking executions.

## Dependencies
Includes: `sys/stat.h`, `fcntl.h`, `unistd.h`, `analyzer-decls.h`. Quoted local/test headers are part of the file contract: `analyzer-decls.h`.

## Integration Points
Analyzer intrinsics in use: `__analyzer_dump_named_constant`. DejaGnu expectations are attached inline through `dg-warning`, `dg-message` directives. `analyzer-decls.h` supplies test-only analyzer hooks used to assert facts or dump internal state. The file exercises library summary integration instead of purely local symbolic execution.

## Risks
Primary regression risk is loss of precision around file-descriptor phase/type mismatch, which would show up as missing warnings, changed note paths, or new false positives. Library summary drift would directly affect the expected analyzer state transitions.

## Test/Build Signals
dg-warning: `"'f' on closed file descriptor 'fd'"`; `"'g' on write-only file descriptor 'fd'"`; `"'h' on read-only file descriptor 'fd'"`; `"'ff' on possibly invalid file descriptor 'fd'"`; `"named constant 'O_ACCMODE' has value '\[0-9\]+'"`. dg-message: `"argument 1 of 'f' must be an open file descriptor, due to '__attribute__\\(\\(fd_arg\\(1\\)\\)\\)'"`; `"argument 1 of 'g' must be a readable file descriptor, due to '__attribute__\\(\\(fd_arg_read\\(1\\)\\)\\)'"`; `"argument 1 of 'h' must be a writable file descriptor, due to '__attribute__\\(\\(fd_arg_write\\(1\\)\\)\\)'"`; `"argument 1 of 'ff' must be an open file descriptor, due to '__attribute__\\(\\(fd_arg\\(1\\)\\)\\)'"`.
