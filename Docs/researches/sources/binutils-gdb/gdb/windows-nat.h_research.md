# Research: sources/binutils-gdb/gdb/windows-nat.h

Source group: `group-000402-ecbd967ea8dc`
Grouped report: `Docs/researches/groups/group-000402-ecbd967ea8dc_research.md`

## `sources/binutils-gdb/gdb/windows-nat.h`
- Purpose: interface and shared data structures for the Windows native target implementation.
- Main types: `windows_solib`, `windows_continue_flag`/`windows_continue_flags`, `windows_private_thread_info`, `windows_per_inferior`, and abstract `windows_nat_target`.
- Important contracts: `windows_per_inferior` extends shared nat/windows process state with DLL tracking, arch register mappings, initialization flags, WOW64/Cygwin fields, and overridable handlers for debug strings, DLL load/unload, and access violations. `windows_nat_target` declares the full target_ops surface plus protected arch-specific hooks for register/context/breakpoint handling.
- Integration role: splits common event/process orchestration from per-architecture register logic. Concrete architecture backends must implement `initialize_windows_arch`, context stepping/continue, register fetch/store, and breakpoint classification.
- Helper infrastructure: debug-print macros, `as_windows_thread_info`, and the `all_windows_threads` iterator/range adapter expose nat-layer thread objects in GDB-native loops.
- Risks: correctness depends on the hidden shared `windows_thread_info` semantics from `nat/windows-nat.h`; multiple inheritance in `windows_private_thread_info` is intentional but nontrivial; comment on replacing the iterator with C++20 ranges shows this is compatibility-driven code.
- Study notes: use this header to understand ownership boundaries before reading `windows-nat.c`; especially note which methods are generic control-plane logic versus architecture-specific overrides.
