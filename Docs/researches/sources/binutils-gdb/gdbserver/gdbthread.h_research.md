# Research: sources/binutils-gdb/gdbserver/gdbthread.h

Source group: `group-000405-8f9940ee7eb6`
Grouped report: `Docs/researches/groups/group-000405-8f9940ee7eb6_research.md`

## `sources/binutils-gdb/gdbserver/gdbthread.h`
- Declares gdbserver’s thread model and thread-iteration/switching APIs.
- `thread_info` stores `ptid_t id`, owning `process_info*`, target-private pointer, optional `regcache`, last resume/status, pending-status flag, active while-stepping tracepoint state, branch-trace pointer, and per-thread GDB options.
- Exposes search/iteration helpers (`find_thread_*`, `for_each_thread`, random selection), current-thread switching, and RAII restoration via `scoped_restore_current_thread`.
- Depends on intrusive-list infrastructure, `gdb::function_view`, `std::unique_ptr`, and forward declarations for tracing/regcache/process types.
- Risks/study notes: ownership is split between process intrusive lists and per-thread `unique_ptr` regcache; `target_data` remains raw `void *`, so lifetime and type safety are entirely external.
