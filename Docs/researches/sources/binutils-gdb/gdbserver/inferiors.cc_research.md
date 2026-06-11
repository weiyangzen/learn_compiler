# Research: sources/binutils-gdb/gdbserver/inferiors.cc

Source group: `group-000405-8f9940ee7eb6`
Grouped report: `Docs/researches/groups/group-000405-8f9940ee7eb6_research.md`

## `sources/binutils-gdb/gdbserver/inferiors.cc`
- Implements process/thread container management for gdbserver inferiors, including current-process/current-thread globals and inferior CWD state.
- Important flows: `process_info::add_thread` inserts into both intrusive list and ptid map; `remove_thread` tears down branch tracing, queued stop replies, current-thread state, and map/list membership; process helpers add/remove/search processes and answer “started vs attached” queries.
- Depends on `process_info`/`thread_info` declarations, intrusive-list containers, breakpoint/symbol-cache cleanup hooks, and common inferior/thread utilities.
- Integration role: central ownership layer used by architecture backends, protocol handlers, and fork/attach code to navigate/process execution state efficiently.
- Risks/study notes: list iteration APIs are mutation-safe by precomputing `next`; `find_thread_in_random` uses `rand()` and global thread state, so selection is nondeterministic and not obviously reproducible; `switch_to_thread(nullptr)` also clears current process.
