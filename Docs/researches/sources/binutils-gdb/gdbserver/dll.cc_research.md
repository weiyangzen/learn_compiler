# Research: sources/binutils-gdb/gdbserver/dll.cc

Source group: `group-000405-8f9940ee7eb6`
Grouped report: `Docs/researches/groups/group-000405-8f9940ee7eb6_research.md`

## `sources/binutils-gdb/gdbserver/dll.cc`
- Maintains per-process loaded DLL bookkeeping for remote library tracking.
- Core operations: `loaded_dll` appends a `dll_info` to `process_info::all_dlls` and marks `dlls_changed`; `unloaded_dll` finds matching entries by base address or name and erases them.
- Depends on `process_info`, `current_process()`, `gdb_assert`, and `std::find_if`; uses `UNSPECIFIED_CORE_ADDR` as a sentinel for “ignore base address”.
- Integration role: feeds process library-change state likely consumed by remote library enumeration/reporting code via `all_dlls` and `dlls_changed`.
- Risks/study notes: unload matching is intentionally permissive and removes the first DLL matching either base or name; missing `loaded_dll` events are tolerated, motivated by observed WOW64 behavior with unnamed DLL unloads.
