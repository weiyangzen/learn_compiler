# Research: sources/gcc/gcc/m2/pge-boot/Glibc.h

## Purpose
This header defines the gm2-facing libc wrapper ABI. It is a large portability layer covering numeric conversion, file descriptors, memory, environment, process, time, terminal, and nonlocal-jump style services.

## Important APIs/Data Structures
Besides a long list of `libc_*` function declarations, it defines `libc_time_t`, `libc_tm`, `libc_timeb`, `libc_exitP`, and related pointer/function-pointer types. The struct layouts for `libc_tm_r` and `libc_timeb_r` are exposed directly so gm2 code can reason about time fields without including host system headers.

## Control Flow
There is no runtime control flow in the header, but the API breadth shows it is intended as the canonical bridge from gm2 code into libc-like services. Callback-bearing declarations such as `libc_atexit` and jump-related APIs widen that bridge beyond simple syscall wrappers.

## Dependencies
The header includes `stdlib.h`, `sys/types.h`, `GSYSTEM.h`, and `stdbool.h`. It assumes several host C types like `size_t`, `ssize_t`, and `off_t` are already meaningful in the including compilation context.

## Integration Points
Modules in this subset such as `GSysStorage.cc` rely on this header instead of raw libc declarations. It is therefore one of the main ABI anchor points between generated gm2 code and the host runtime.

## Risks
The declaration set is much larger than the implementation visible in `Glibc.cc`, so isolated linking against this subset is incomplete. The exposed struct layouts and callback types also bake in host assumptions that can drift across platforms if not validated carefully.

## Test/Build Signals
The key build signal is consistency between declared and implemented wrapper sets across the full bootstrap. Runtime tests should sample each functional family rather than assuming the wrapper layer is uniform just because the header is large.
