# Research: sources/binutils-gdb/gdbserver/inferiors.h

Source group: `group-000405-8f9940ee7eb6`
Grouped report: `Docs/researches/groups/group-000405-8f9940ee7eb6_research.md`

## `sources/binutils-gdb/gdbserver/inferiors.h`
- Declares `process_info` and the public inferior-management API.
- `process_info` holds pid/attach state, detach flag, symbol cache, breakpoint lists, syscall filter vector, target description pointer, target-private data, DLL tracking, startup flag, and private thread containers/map.
- Exposes process traversal/search helpers, thread add/remove/find/iterate methods, current process/thread globals, process switching, and inferior CWD setter.
- Depends on intrusive lists, GDB unordered_map, DLL model, and multiple forward-declared runtime structures.
- Risks/study notes: much of the state is raw-pointer managed (`symbol_cache`, breakpoint lists, `priv`, `tdesc`), so destruction discipline lives in implementation code rather than types.
