# Research: sources/distcc/src/exec.h

## Purpose
- Declares the execution-control API used by distcc code that spawns compiler or helper subprocesses.

## Important APIs/Data Structures
- Exported functions are `dcc_redirect_fds`, `dcc_spawn_child`, `dcc_collect_child`, `dcc_critique_status`, `dcc_note_execution`, `dcc_new_pgrp`, and `dcc_reset_signal`.
- The API exposes PID/status-oriented process control rather than higher-level abstractions.
- `dcc_note_execution` depends on `struct dcc_hostdef`, tying execution logging to parsed host metadata.

## Control Flow
- Declarative only. The implied lifecycle is redirect descriptors, spawn a child, wait/collect status, and then critique/report the result.

## Dependencies
- No includes in the header; it assumes consumers already see the required type declarations such as `struct dcc_hostdef` and `pid_t`.
- Implementations live in `exec.c`.

## Integration Points
- Used by compilation and server-management paths that need a common child-process contract.
- The exposed signal/process-group helpers indicate reuse outside simple compile execution.

## Risks
- Minimal type insulation means include ordering matters.
- The API exposes raw ints for status and file descriptors, which preserves C portability but weakens misuse protection.

## Test/Build Signals
- Header acts as the linker-visible contract for `exec.c`.
- Build issues would likely appear as missing type declarations or signature drift between callers and implementation.
