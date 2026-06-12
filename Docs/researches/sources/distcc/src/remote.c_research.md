# Research: sources/distcc/src/remote.c

## Purpose
- Implements the client-side remote compilation path: connect to a host, send request metadata and inputs, wait for preprocessing if needed, retrieve results, and report throughput/outcomes.

## Important APIs/Data Structures
- Key functions are `dcc_remote_connect`, `dcc_wait_for_cpp`, `dcc_send_header`, `dcc_check_unsupported_directives`, and `dcc_compile_remote`.
- Uses `struct dcc_hostdef`, child PIDs for local preprocessing/SSH, and network file descriptors.
- Integrates status/phase reporting through `dcc_note_state` and execution logging through `dcc_note_execution`.

## Control Flow
- `dcc_compile_remote` records start time, logs the chosen host, marks the remote phase, connects via TCP or SSH, optionally performs auth, sends the request header/cwd/argv, and streams inputs.
- If preprocessing runs locally, `dcc_wait_for_cpp` waits for the cpp child and validates its exit status before the full send proceeds.
- After transmission it retrieves result files, closes/unlocks resources, and logs transfer rate/performance.
- `dcc_check_unsupported_directives` scans preprocessed source for directives that may invalidate remote compilation assumptions.

## Dependencies
- Depends directly on `hosts.h`, `exec.h`, `lock.h`, and `exitcode.h`.
- Also relies on many unlisted transport/auth/compile helpers: RPC framing, SSH/TCP connection helpers, result retrieval, bulk transfer, and state tracking.

## Integration Points
- This is the core junction between scheduling, transport, preprocessing, locking, and result handling in distributed compilation.
- Its behavior is shaped by host capabilities parsed in `hosts.c` and by IO primitives from `io.c`.

## Risks
- Long control path with many failure points makes cleanup discipline critical.
- Mixing local preprocessing, remote execution, authentication, and transport compression increases combinatorial complexity.
- Unsupported-directive scanning is heuristic and may fail open or fail closed on corner cases.

## Test/Build Signals
- High-value integration module that needs end-to-end tests with mock or real distcc servers.
- Timing and transfer-rate logging indicate performance as well as correctness is a concern in this path.
