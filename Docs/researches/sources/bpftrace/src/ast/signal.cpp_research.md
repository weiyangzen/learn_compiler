# Research: sources/bpftrace/src/ast/signal.cpp

Source group: `group-004691-b2c47bf976bb`
Grouped report: `Docs/researches/groups/group-004691-b2c47bf976bb_research.md`

## `sources/bpftrace/src/ast/signal.cpp`
- Purpose: converts signal names to numeric signal constants.
- Important symbols: static `signals` map and `signal_name_to_num()`.
- Dependencies: `<csignal>` constants via `signal_bt.h`; uses `std::ranges::for_each` to uppercase input.
- Integration role: utility for user-facing signal parsing elsewhere in the runtime/compiler stack.
- Risks: only signals present in the static table are supported; absent platform-specific signals resolve to `-1`.
