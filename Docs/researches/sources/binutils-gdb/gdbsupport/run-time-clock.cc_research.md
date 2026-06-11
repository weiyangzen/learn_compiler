# Research: sources/binutils-gdb/gdbsupport/run-time-clock.cc

Source group: `group-000415-88c5fdb7013b`
Grouped report: `Docs/researches/groups/group-000415-88c5fdb7013b_research.md`

## `sources/binutils-gdb/gdbsupport/run-time-clock.cc`
Purpose: implements chrono-style CPU runtime clocks for combined, user, and system time.

Key symbols: `run_time_clock::now`, helper `timeval_to_microseconds`, `get_run_time_thread_scope_available`, `get_run_time(user, system, scope)`.

Dependencies/integration: uses `getrusage` when available, otherwise falls back to `get_run_time()` from elsewhere; thread/process scope selected via `RUSAGE_THREAD` or `RUSAGE_SELF`.

Risks/study notes: if thread-scope accounting is unavailable, requested thread scope silently degrades to process scope; no error handling around `getrusage` is shown.
