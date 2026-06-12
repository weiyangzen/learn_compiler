# Research: sources/cmake/Utilities/cmcurl/lib/sigpipe.h

## Purpose
This header contains the inline policy for temporarily suppressing `SIGPIPE` during libcurl internal operations on platforms where that signal is relevant. It preserves and restores the caller’s original signal disposition unless the easy handle requests `CURLOPT_NOSIGNAL`.

## Important APIs/data structures
- `struct Curl_sigpipe_ctx`
  - active variant stores previous `struct sigaction` plus a cached `no_signal` bit
  - fallback variant stores only a dummy field
- Inline helpers:
  - `sigpipe_init()`
  - `sigpipe_ignore()`
  - `sigpipe_restore()`
  - `sigpipe_apply()`
- Fallback no-op macros when `sigaction` is unavailable or `USE_SO_NOSIGPIPE` is in effect.

## Control flow
When the active implementation is compiled in, `sigpipe_init()` zeroes the context and defaults `no_signal` to true. `sigpipe_ignore()` snapshots `data->set.no_signal`; if signals are allowed, it reads the existing `SIGPIPE` handler, changes it to `SIG_IGN`, and stores the prior state. `sigpipe_restore()` reinstalls the saved action. `sigpipe_apply()` is a convenience that re-synchronizes the signal state if the associated easy handle changes. On platforms using socket-level `SO_NOSIGPIPE` or lacking `sigaction`, all helpers collapse to no-ops.

## Dependencies
- `curl_setup.h`
- `signal.h` when `HAVE_SIGACTION && !USE_SO_NOSIGPIPE`
- `struct Curl_easy` for `data->set.no_signal`

## Integration points
- Low-level network send/receive code can bracket vulnerable operations with these helpers instead of managing `SIGPIPE` directly.
- `setopt.c` controls the `no_signal` flag that this header consumes.

## Risks
- Manipulating process-global signal handlers is inherently delicate in multithreaded programs.
- Correct restore pairing is mandatory; using `sigpipe_restore()` without a matching ignore call would be unsafe.
- Platform branches mean some builds rely on socket options while others rely on signal masking.

## Test/build signals
- Build signals hinge on `HAVE_SIGACTION` and `USE_SO_NOSIGPIPE`.
- Runtime validation should cover both `CURLOPT_NOSIGNAL` true and false, especially around failing socket writes that would otherwise raise `SIGPIPE`.
