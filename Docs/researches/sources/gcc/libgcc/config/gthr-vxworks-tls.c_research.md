# Research: sources/gcc/libgcc/config/gthr-vxworks-tls.c

## Purpose
Implements the VxWorks gthread TLS backend, including key allocation, per-thread value storage, generation tracking, and destructor dispatch during task deletion.

## Important APIs/Data Structures
- A small global key table records destructor functions and active generations.
- Per-thread TLS storage blocks hold values plus generation numbers.
- Public APIs implement key create/delete and get/set specific value operations.

## Control Flow
Keys are allocated from a fixed-size table, per-thread storage is allocated lazily on first use, and a task-delete hook walks live keys to run valid destructors before freeing thread data.

## Dependencies
Depends on VxWorks TLS hooks, task-delete hooks, version macros, and the gthread mutex/once support.

## Integration Points
This module is the TLS engine used by the VxWorks thread backend and by libstdc++ facilities that rely on gthread key storage.

## Risks
The hard cap on key count and the delicate hook-registration lifecycle are the main design risks.

## Test/Build Signals
Build signal is successful compilation across RTP/kernel and VxWorks version variants. Runtime signal is correct destructor execution, stale-generation rejection, and graceful key exhaustion behavior.
