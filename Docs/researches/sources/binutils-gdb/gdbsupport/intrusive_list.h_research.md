# Research: sources/binutils-gdb/gdbsupport/intrusive_list.h

Source group: `group-000414-e328016504ee`
Grouped report: `Docs/researches/groups/group-000414-e328016504ee_research.md`

## `sources/binutils-gdb/gdbsupport/intrusive_list.h`
Full intrusive doubly-linked list template with base/member-node adaptation, forward/reverse iterators, splice/insert/erase, and explicit unlink-state tracking via `INTRUSIVE_LIST_UNLINKED_VALUE`. It avoids allocation and keeps element lifetime external; risks are strong invariants around linking/unlinking, no ownership, and easy misuse if nodes are moved/destroyed while linked.
