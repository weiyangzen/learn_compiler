# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sse-os-support.h

## Purpose
This header abstracts the OS-level permission check for executing SSE instructions. In the current testsuite copy it is a stub that always returns true, letting the runtime harness skip OS-specific probing logic.

## Important APIs/Data Structures
- Local entry points/helpers: `sse_os_support`.

## Control Flow
- The only function returns `1` unconditionally, so every harness caller treats OS support as available.

## Dependencies
- Dependencies are expressed mostly through the intrinsic headers and DejaGnu directives embedded in the file.

## Integration Points
- Used only via `sse-check.h` and `sse2-check.h`, so any change here propagates to nearly every runtime SSE/SSE2 testcase in this directory.

## Risks
- Because this is shared support code, a small local change can fan out across many unrelated runtime tests in the same directory.

## Test/Build Signals
