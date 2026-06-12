# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sibcall-1.c

## Purpose
This compile-only test checks sibling-call optimization for an indirect function pointer call on non-PIC, non-x32 targets. The goal is that GCC tail-calls through the function pointer without inserting an unnecessary move.

## Important APIs/Data Structures
The only external object is `int (*foo)(int)`. `boo` is the sole function under test.

## Control Flow
`boo` forwards its single argument directly to `(*foo)(a)` and returns the result. This is the canonical shape for a sibling call. The `dg-final` directive scans assembly to ensure no `mov` appears, indicating the tail call path did not need an extra register shuffle.

## Dependencies
It depends on GCC's sibcall optimization and on target restrictions requiring a non-PIC environment.

## Integration Points
The file serves as a minimal regression test for x86 indirect tail-call formation.

## Risks
The scan is coarse: any `mov` in the function body would fail the test, even if unrelated to the call itself. The test is therefore concise but sensitive to surrounding codegen changes.

## Test/Build Signals
Success is a clean compile at `-O2` with no `mov` matches in assembly for eligible targets.
