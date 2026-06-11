# Research: sources/bpftrace/src/log.cpp

Source group: `group-004693-7f4c58ec77f1`
Grouped report: `Docs/researches/groups/group-004693-7f4c58ec77f1_research.md`

## `sources/bpftrace/src/log.cpp`
- Purpose: implements centralized logging sink plus RAII log streams.
- Important symbols: `Log::take_input()` formats severity, optional source location/context, and ANSI colors; `LogStream::~LogStream()` flushes accumulated text on scope exit; `LogStreamBug::~LogStreamBug()` always logs and aborts.
- Dependencies: `log.h`, `std::optional`, stream formatting.
- Integration role: shared diagnostics path for warnings/errors/debug output across CLI, runtime, and internal bug checks.
- Risks: `enabled_map_[type]` uses `operator[]`, so querying an unknown `LogType` would insert defaults, though current enum coverage is complete. `BUG` logging is process-terminating by destructor side effect.
- Study notes: debug logs get `[file:line]` prefixes automatically; trailing newline trimming in `take_input()` avoids double-spacing.
