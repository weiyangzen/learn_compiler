# Research: sources/binutils-gdb/gdbserver/dll.h

Source group: `group-000405-8f9940ee7eb6`
Grouped report: `Docs/researches/groups/group-000405-8f9940ee7eb6_research.md`

## `sources/binutils-gdb/gdbserver/dll.h`
- Declares the minimal DLL-tracking model used by gdbserver.
- Important symbols: `dll_info` with `std::string name` and `CORE_ADDR base_addr`, plus overloads of `loaded_dll`/`unloaded_dll` for current-process and explicit-process use.
- Depends on `CORE_ADDR`, `std::string`, `std::list`, and forward-declared `process_info`.
- Integration role: embedded into `process_info` as `all_dlls`, forming the ABI-neutral representation of shared-library load state.
- Risks/study notes: matching/removal policy is implemented in `dll.cc`; header alone does not encode uniqueness guarantees for `(name, base_addr)`.
