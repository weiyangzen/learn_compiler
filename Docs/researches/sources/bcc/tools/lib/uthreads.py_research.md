# Research: sources/bcc/tools/lib/uthreads.py

Source group: `group-000080-ef043ae8fb10`
Grouped report: `Docs/researches/groups/group-000080-ef043ae8fb10_research.md`

## `sources/bcc/tools/lib/uthreads.py`
- Purpose: emits thread creation/destruction events for pthreads and optionally Java runtime threads.
- Important symbols/config: `thread_event_t` carries runtime/native IDs, event type, and optional thread name; `trace_pthread` uses `pthread_start` USDT, while Java adds `thread__start` and `thread__stop`.
- Dependencies/integration: uses USDT only; shell wrapper `javathreads.sh` hardwires Java mode.
- Risks/study notes: `print_event` compares `event.type` to `"pthread"` directly even though it is a ctypes char array, so Python 3 bytes/string handling deserves scrutiny; non-Java mode still requires the target to expose `pthread_start` USDT.
