# Research: sources/bpftrace/tests/log.cpp

Source group: `group-004700-115946e16726`
Grouped report: `Docs/researches/groups/group-004700-115946e16726_research.md`

## `sources/bpftrace/tests/log.cpp`
- Purpose: tests logging stream formatting, colorization, location/context emission, log-type enable/disable behavior, and fatal `BUG` logging.
- Important symbols: `LOG(...)` macro variants, `ENABLE_LOG`/`DISABLE_LOG`, singleton `Log::get()`, `LogColor`, and death tests for `LOG(BUG)`.
- Dependencies: `log.h`, `std::ostringstream`, temporary `std::cerr` redirection, `gtest`.
- Integration role: covers the common diagnostics/logging surface used by the rest of the codebase.
- Risks/study notes: tests rely on global singleton state being reset (`set_colorize(false)`, re-enable warning); `BUG` output includes file/line via `__FILE__`/`__LINE__`, so failure regexes are line-sensitive.
