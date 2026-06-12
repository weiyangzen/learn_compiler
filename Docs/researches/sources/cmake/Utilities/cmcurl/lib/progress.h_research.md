# Research: sources/cmake/Utilities/cmcurl/lib/progress.h

## Purpose
`progress.h` declares libcurl's internal progress and timing API. It gives the rest of the transfer stack a stable way to timestamp phases, update counters, trigger callbacks, and manage pause-aware progress behavior.

## Important APIs/Data Structures
- `timerid` enumerates the tracked transfer milestones, including `TIMER_STARTOP`, `TIMER_NAMELOOKUP`, `TIMER_CONNECT`, `TIMER_STARTTRANSFER`, `TIMER_POSTRANSFER`, and `TIMER_REDIRECT`.
- The exported API includes time accessors (`Curl_pgrs_now`, `Curl_pgrsTime`, `Curl_pgrsTimeWas`, `Curl_pgrsStartNow`), counter setters/incrementers, pause notifications, and update/check functions.

## Control Flow
- The header does not implement flow itself, but it defines a lifecycle used throughout libcurl:
  start a transfer, mark milestone timers, update byte counters during I/O, pause/unpause when readers or writers stall, and call `Curl_pgrsUpdate`/`Curl_pgrsCheck` periodically.

## Dependencies
- Depends on `curlx/timeval.h` for `struct curltime` and on `struct Curl_easy` definitions from the implementation side.

## Integration Points
- Used by request, pingpong, PSL cache, RTSP, POP3, and transfer logic to share timing semantics.
- Exposes both meter/callback updates and no-meter updates, letting code paths avoid recursive callback behavior when needed.

## Risks
- The API spans both user-visible progress and internal timing metrics, so misuse can distort public performance data or callback cadence.
- Timer ids are semantic contracts; reordering or repurposing them would affect multiple subsystems.

## Test/Build Signals
- The declarations correspond to `UNITTEST`-annotated helpers in `progress.c`.
- There are no header-local tests, but widespread compile usage makes interface drift visible quickly.
