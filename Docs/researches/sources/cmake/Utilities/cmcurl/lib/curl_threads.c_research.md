# Research: sources/cmake/Utilities/cmcurl/lib/curl_threads.c

## Purpose
- Implements libcurl's private thread and condition-variable abstraction for POSIX and Windows backends.

## Important APIs/Data Structures
- Public helpers are `Curl_thread_create`, `Curl_thread_destroy`, `Curl_thread_join`, `Curl_cond_signal`, `Curl_cond_wait`, and `Curl_cond_timedwait`.
- POSIX thread creation uses an internal `struct Curl_actual_call` to adapt libcurl's thread function signature to `pthread_create`.

## Control Flow
- Under POSIX, `Curl_thread_create` heap-allocates both a `pthread_t` holder and a thunk payload, then starts `curl_thread_create_thunk`, which calls the real function and frees the payload.
- Thread destruction either detaches/frees the POSIX thread handle wrapper or closes the Windows handle.
- `Curl_cond_timedwait` translates a relative timeout in milliseconds into the backend's wait API: POSIX computes an absolute `timespec` using wall-clock time, while Windows calls `SleepConditionVariableCS`.

## Dependencies
- Depends on `curl_setup.h`, `curl_threads.h`, and `curlx/timeval.h`.
- Uses pthreads or Win32 thread/condition APIs depending on compile-time selection.

## Integration Points
- Shared-handle code and any internal worker/async logic use these helpers instead of raw pthread/Win32 APIs.
- The condition-variable timeout API returns libcurl `CURLcode` values so callers can stay in libcurl's error domain.

## Risks
- POSIX uses wall-clock time for timed waits because `pthread_cond_timedwait` expects absolute time; system clock jumps can affect timeout behavior.
- The POSIX `curl_thread_t` is a heap-allocated pointer to `pthread_t`, so ownership mistakes differ from normal pthread usage.
- Error mapping on Windows is coarse and intentionally collapses several failures to `EACCES` or `EINVAL`.

## Test/Build Signals
- Contains platform split points that require both POSIX and Windows builds for confidence.
- Timeout/error behavior is observable through integration tests that exercise async waits rather than by local unit-test markers.

