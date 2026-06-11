# Research: sources/binutils-gdb/gdbsupport/event-pipe.h

Source group: `group-000414-e328016504ee`
Grouped report: `Docs/researches/groups/group-000414-e328016504ee_research.md`

## `sources/binutils-gdb/gdbsupport/event-pipe.h`
Declares `event_pipe`, a move-disabled RAII wrapper around a two-fd self-pipe with `open_pipe`, `close_pipe`, `event_fd`, `flush`, and `mark`. Study note: this is a minimal primitive, not a general message queue; semantics are “wakeup happened”, not “count events”.
