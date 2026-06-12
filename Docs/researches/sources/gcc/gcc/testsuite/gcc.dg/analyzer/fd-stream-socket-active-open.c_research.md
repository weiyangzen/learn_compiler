# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/fd-stream-socket-active-open.c

## Purpose
This file is a GCC analyzer testsuite input focused on file-descriptor and socket state-machine tracking, including access mode, protocol phase, and leak behavior. It encodes the scenario through `test_active_open_from_scratch`, `test_active_open_from_connect`, `test_active_open_from_connect_constant`. The expected signal is expressed through diagnostics such as `"state: 'fd-invalid'"`; `"TRUE"`; `"state: 'fd-new-stream-socket'"`; `"TRUE"`; `"state: 'fd-new-stream-socket'"`.

## Important APIs/Data Structures
Defined functions: `test_active_open_from_scratch`, `test_active_open_from_connect`, `test_active_open_from_connect_constant`. Named data structures/types: `struct sockaddr_un`, `struct sockaddr`. Notable called APIs/builtins: `socket`, `__analyzer_dump_state`, `__analyzer_eval`, `memset`, `strncpy`, `connect`, `close`, `write`, `read`. Analyzer-only hooks: `__analyzer_dump_state`, `__analyzer_eval`.

## Control Flow
The scenario is split across 3 defined functions, led by `test_active_open_from_scratch`, `test_active_open_from_connect`, `test_active_open_from_connect_constant`. Control flow uses 4 `if` constructs to force distinct analyzer states. Resource-release calls are intentionally placed on only some paths so the analyzer must distinguish safe and leaking executions. The file also asks the analyzer to expose internal path/state information, so control-flow shape matters to the expected diagnostics.

## Dependencies
Includes: `string.h`, `sys/socket.h`, `sys/un.h`, `unistd.h`, `errno.h`, `analyzer-decls.h`. Quoted local/test headers are part of the file contract: `analyzer-decls.h`. Execution context is constrained by directives such as `dg-require-effective-target sockets`.

## Integration Points
Analyzer intrinsics in use: `__analyzer_dump_state`, `__analyzer_eval`. DejaGnu expectations are attached inline through `dg-warning` directives. `analyzer-decls.h` supplies test-only analyzer hooks used to assert facts or dump internal state. The file exercises library summary integration instead of purely local symbolic execution.

## Risks
Primary regression risk is loss of precision around path/debug output, which would show up as missing warnings, changed note paths, or new false positives. Library summary drift would directly affect the expected analyzer state transitions.

## Test/Build Signals
dg-require-effective-target: `sockets`. dg-warning: `"state: 'fd-invalid'"`; `"TRUE"`; `"state: 'fd-new-stream-socket'"`; `"TRUE"`; `"state: 'fd-new-stream-socket'"`.
