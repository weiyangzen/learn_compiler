# Research: sources/cmake/Tests/CMakeLib/testUVProcessChainHelper.cxx

## Purpose
This file is a helper executable used by `testUVProcessChain.cxx`. It implements small subcommands with predictable timing, stdout/stderr behavior, exit codes, and crash semantics so the process-chain tests can assert pipeline outcomes.

## Important APIs/Data Structures
- `getStdin()`: reads all of stdin into a string.
- Subcommands chosen by `argv[1]`: `echo`, `capitalize`, `dedup`, and `pwd`.
- Uses `cmsysString_toupper` and `cmsys::SystemTools::GetCurrentWorkingDirectory`.
- On Windows it references `STATUS_ACCESS_VIOLATION`.

## Control Flow
- The program returns `-1` if no subcommand is supplied or the command is unknown.
- `echo` sleeps 6 seconds, writes `HELLO world!` to stdout, writes `1` to stderr, and returns `0`.
- `capitalize` sleeps 12 seconds, uppercases stdin, writes stderr marker `2`, and returns `1`.
- `dedup` reads stdin, removes duplicate characters while preserving first occurrences, writes stderr marker `3`, then terminates abnormally via `abort()` on POSIX or access-violation status on Windows.
- `pwd` prints the current working directory and returns `0`.

## Dependencies
- `cmsys/String.h` and `cmsys/SystemTools.hxx`.
- Standard chrono, thread, set, stream, and string headers.
- Windows API header under `_WIN32`.

## Integration Points
- Its stderr markers `1`, `2`, and `3` are used by the parent test to verify pipeline ordering and merged-stream behavior.
- The sleep durations create deterministic staggered completion so `cmUVProcessChain::Wait(timeout)` can be tested meaningfully.
- The abnormal `dedup` termination drives exception-code mapping in the parent process-chain test.

## Risks
- Behavior is intentionally artificial and timing-based, so external slowdown could affect timeout assumptions in the parent test.
- The helper is not a standalone correctness target; changing any output string or exit behavior would cascade into multiple upstream expectations.

## Test/Build Signals
- No self-checking test harness exists in this file.
- Its signal is indirect: parent tests pass only if this executable preserves its documented stdout/stderr, exit status, and timing contracts.
