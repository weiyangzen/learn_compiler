# Research: sources/cmake/Utilities/cmcurl/lib/ratelimit.c

## Purpose
`ratelimit.c` implements libcurl's token-bucket bandwidth limiter. It tracks token accrual over time, optional burst caps, blocking/unblocking state, and wait-time estimation for both upload and download paths.

## Important APIs/Data Structures
- `struct Curl_rlimit` stores rate/burst values in per-second and per-step units, the step interval, current tokens, spare microseconds, timestamp, and blocked state.
- `Curl_rlimit_init` initializes a limiter from configured rates.
- `Curl_rlimit_start` resets a limiter for a new transfer and optionally tunes the step geometry to fit a known total token budget.
- `Curl_rlimit_avail`, `Curl_rlimit_drain`, `Curl_rlimit_wait_ms`, and `Curl_rlimit_next_step_ms` are the core runtime APIs.
- `Curl_rlimit_active`, `Curl_rlimit_is_blocked`, and `Curl_rlimit_per_step` expose state inspection.

## Control Flow
- `Curl_rlimit_init` sets a default one-second step and starts with one step's worth of tokens available.
- `rlimit_update` is the central maintenance routine: it computes elapsed microseconds, converts whole elapsed steps into token gain, caps token count to the burst setting, and preserves leftover partial-step time in `spare_us`.
- `Curl_rlimit_start` restores default parameters and then calls `rlimit_tune_steps`, which shrinks the effective step size when the caller knows the total bytes to consume and wants the final shortfall bias reduced.
- `Curl_rlimit_avail` updates the bucket and returns available tokens, `INT64_MAX`, or zero when blocked.
- `Curl_rlimit_drain` subtracts spent tokens after I/O progress.
- `Curl_rlimit_wait_ms` estimates how long until the bucket becomes positive again, including debt when callers have overdrawn into negative tokens.
- `Curl_rlimit_block` toggles hard blocking; unblocking restarts the limiter fresh without awarding tokens for the blocked interval.

## Dependencies
- Uses time utilities from `curlx/timeval.h` and state/storage from `urldata.h`.
- The limiter is consumed through progress tracking and transfer scheduling rather than directly performing I/O.

## Integration Points
- Upload and download progress counters call `Curl_rlimit_drain`.
- Request and transfer code query the limiter to decide whether send/receive work should proceed or pause.
- Pause/unpause behavior in `request.c` resets blockers through `Curl_rlimit_block`.

## Risks
- Integer arithmetic and saturation behavior are deliberate; careless changes can produce overflow, negative wait times, or unlimited token growth.
- Step tuning is optimized for known total sizes and short transfers; mistakes there would distort observed rates, especially near completion.
- A rate of zero means unlimited unless blocked, which is semantically convenient but easy to misread.

## Test/Build Signals
- No feature guards: this logic is core infrastructure.
- No `UNITTEST` annotations are present, but the narrow API and pure arithmetic/time behavior make it a good candidate for deterministic tests.
- Visible runtime signals include throttled throughput and nonzero wait estimates.
