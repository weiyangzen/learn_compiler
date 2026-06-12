# Research: sources/cmake/Utilities/cmcurl/lib/progress.c

## Purpose
`progress.c` implements libcurl's transfer progress, timing, meter output, speed estimation, low-speed timeout enforcement, and byte accounting for uploads and downloads.

## Important APIs/Data Structures
- `Curl_pgrs_now` is the shared time source for transfer code.
- `Curl_pgrsStartNow`, `Curl_pgrsTime`, and `Curl_pgrsTimeWas` capture lifecycle timestamps such as connect, pretransfer, start-transfer, and redirect timing.
- `Curl_pgrsReset`, `Curl_pgrsResetTransferSizes`, `Curl_pgrsSetDownloadSize`, `Curl_pgrsSetUploadSize`, and `Curl_pgrsSetUploadCounter` manage size/counter state.
- `Curl_pgrs_download_inc`, `Curl_pgrs_upload_inc`, and `Curl_pgrs_deliver_inc` update byte counters and integrate with rate limiting.
- `Curl_pgrsUpdate`, `Curl_pgrsCheck`, and `Curl_pgrsDone` drive callbacks and the terminal progress meter.
- `time2str` and `max6out` are `UNITTEST` formatting helpers for human-readable meter output.

## Control Flow
- `Curl_pgrsStartNow` initializes a fresh transfer timing window and resets speed records.
- `progress_calc` is the core periodic updater: it computes elapsed time, average upload/download speeds, records periodic samples, computes `current_speed`, and determines whether enough time has passed to refresh output.
- `pgrsupdate` invokes either the modern `fxferinfo` callback or deprecated `fprogress` callback, then optionally prints the meter line if progress is visible and no callback suppresses it.
- `Curl_pgrsCheck` extends plain progress updating with `pgrs_speedcheck`, which aborts transfers that remain below the configured low-speed threshold for too long.
- Meter formatting uses `pgrs_estimates`, `time2str`, and `max6out` to print total/received/transferred percentages, average speeds, and time estimates.
- Byte increment functions also drain the upload/download token buckets in `data->progress.{dl,ul}.rlimit`, coupling progress tracking with bandwidth limiting.

## Dependencies
- Uses `urldata.h` progress state, `multiif.h` for shared `multi->now`, `transfer.h` pause/send state helpers, and `curlx/strcopy.h`.
- Relies on rate limiting helpers from `ratelimit.c` through the progress struct fields.
- Uses callback pointers and settings from `data->set`.

## Integration Points
- Called broadly by connection, request, and transfer code to timestamp protocol milestones and update byte counters.
- Feeds user-visible progress callbacks and stderr meter output.
- Provides shared time snapshots used elsewhere, including PSL cache expiry and pingpong response timing.

## Risks
- Timing values accumulate across redirects and retries; errors in `Curl_pgrsTimeWas` semantics can distort public timing metrics.
- Low-speed aborts explicitly ignore paused transfers. Any pause-state desynchronization can create false timeouts or missed stalls.
- Speed estimation uses a rolling sample window and special end-of-transfer handling to avoid short final bursts inflating the rate; changes here can affect user-observed metrics significantly.

## Test/Build Signals
- `time2str`, `max6out`, and `pgrs_speedcheck` are tagged with `UNITTEST`, indicating direct unit-test coverage hooks.
- Meter output is conditionally compiled out under `CURL_DISABLE_PROGRESS_METER`, but callbacks and timing logic remain active.
- Runtime behavior is easy to validate through callback invocation, stderr meter output, and low-speed timeout failures.
