# Research: sources/gcc/config/gthr.m4

## Purpose
`gthr.m4` resolves GCC’s thread model and maps that model to the correct `gthr-*.h` implementation header used by runtime libraries.

## Important APIs/Data Structures
It provides `GCC_AC_THREAD_MODEL` and `GCC_AC_THREAD_HEADER`. The key variables are `gcc_cv_target_thread_file`, legacy alias `target_thread_file`, and substituted `thread_header`.

## Control Flow
`GCC_AC_THREAD_MODEL` queries `$CC -v`, extracts the `Thread model:` line with `sed`, and caches the result. `GCC_AC_THREAD_HEADER` then runs a case dispatch from model name to a concrete header path such as `gthr-posix.h`, `gthr-single.h`, or platform-specific files under `config/`, failing with `AC_MSG_ERROR` for unknown models.

## Dependencies
The first macro depends on the compiler driver printing thread-model metadata in a stable format. The second depends on GCC’s internal header layout matching the hard-coded model map.

## Integration Points
Runtime library configure scripts use this pair to align their thread abstraction layer with the compiler that will build or consume them. The substituted `thread_header` typically feeds generated make variables or config headers.

## Risks
Parsing compiler verbose output is fragile if vendors change formatting. The mapping table is closed-world; newly introduced thread models will fail configuration until this file is updated.

## Test/Build Signals
Positive signals are a non-empty `target_thread_file` and a resolved `thread_header`. A new or unsupported thread model produces an immediate configure error rather than a later compile failure.
