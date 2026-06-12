# Research: sources/gcc/gcc/testsuite/jit.dg/test-target-info.c
## Purpose
Validates `gcc_jit_context_get_target_info` and a small set of target capability queries through a custom harness `main`.

## Important APIs/Data Structures
Uses `gcc_jit_context_get_target_info`, `gcc_jit_target_info_cpu_supports`, `gcc_jit_target_info_supports_target_dependent_type`, and `gcc_jit_target_info_release`. The file also provides its own `main` to run the reflection step outside the standard harness flow.

## Control Flow
`create_code` and `verify_code` are empty because the real work happens in `main`. `main` acquires a context, fetches target info, checks that `sse2` is supported and that `GCC_JIT_TYPE_INT128_T` is available, releases the target-info object and context, then runs the ordinary `test_jit` loop five times.

## Dependencies
Depends on `libgccjit.h` and `harness.h`; the dejagnu guard restricts this to `x86_64`.

## Integration Points
This is a target-reflection API test combined with harness customization. It validates a pre-compilation information path rather than generated code execution.

## Risks
Target-info queries are architecture- and configuration-sensitive. Hard-coded expectations like `sse2 == 1` and `int128` support make the test intentionally platform-specific.

## Test/Build Signals
Signals are successful target-info queries before the harness loop and then five repeated standard test iterations.
