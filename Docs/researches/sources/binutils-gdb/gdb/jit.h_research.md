# Research: sources/binutils-gdb/gdb/jit.h

Source group: `group-000322-559fcdcbedc1`
Grouped report: `Docs/researches/groups/group-000322-559fcdcbedc1_research.md`

## `sources/binutils-gdb/gdb/jit.h`
- Purpose: shared declarations for GDB’s JIT support, including inferior-visible protocol structures and objfile-attached metadata.
- Important symbols/configuration: protocol enum `jit_actions_t` with fixed values (`JIT_NOACTION`, `JIT_REGISTER`, `JIT_UNREGISTER`); transport structs `jit_code_entry` and `jit_descriptor`; objfile metadata structs `jiter_objfile_data` and `jited_objfile_data`; exported hooks `jit_breakpoint_re_set` and `jit_event_handler`.
- Dependencies: relies on `CORE_ADDR`, `ULONGEST`, `objfile`, `inferior`, `minimal_symbol`, and `breakpoint`.
- Integration role: `jit_descriptor`/`jit_code_entry` mirror the in-inferior protocol, while `jiter_objfile_data` and `jited_objfile_data` let normal objfiles and generated objfiles carry JIT bookkeeping inside GDB.
- Risks: comments explicitly state enum values are protocol-stable and cannot change. Metadata fields like `cached_code_address` and breakpoint ownership are critical for relocation-aware reinstallation and deletion cleanup.
- Study notes: this header separates “JIT producer” metadata from “JIT-generated objfile” metadata, which is useful when tracing lifetime and ownership.
