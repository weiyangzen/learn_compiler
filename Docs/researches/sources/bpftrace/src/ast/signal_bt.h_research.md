# Research: sources/bpftrace/src/ast/signal_bt.h

Source group: `group-004691-b2c47bf976bb`
Grouped report: `Docs/researches/groups/group-004691-b2c47bf976bb_research.md`

## `sources/bpftrace/src/ast/signal_bt.h`
- Purpose: declares signal conversion helper without colliding with libc `<signal.h>`.
- Important symbols: `signal_name_to_num(const std::string&)`.
- Study note: filename choice is deliberate to avoid header shadowing.
