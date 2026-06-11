# Research: sources/binutils-gdb/gdbsupport/gdb-checked-static-cast.h

Source group: `group-000414-e328016504ee`
Grouped report: `Docs/researches/groups/group-000414-e328016504ee_research.md`

## `sources/binutils-gdb/gdbsupport/gdb-checked-static-cast.h`
Defines `gdb::checked_static_cast` for related polymorphic pointer/reference types, using `dynamic_cast` assertions in `DEVELOPMENT` builds and `static_cast` otherwise. It is a debugging aid for downcasts/upcasts; study the documented limitation that some virtual-base cases can pass the runtime check yet still be invalid for the final `static_cast`.
