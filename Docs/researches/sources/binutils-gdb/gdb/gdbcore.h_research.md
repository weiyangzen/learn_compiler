# Research: sources/binutils-gdb/gdb/gdbcore.h

Source group: `group-000310-d94365cf43cc`
Grouped report: `Docs/researches/groups/group-000310-d94365cf43cc_research.md`

## `sources/binutils-gdb/gdb/gdbcore.h`
- Purpose: machine-independent declarations for core-file handling and inferior memory/code access in GDB.
- Important symbols/configuration:
  - Memory helpers: `read_memory`, `read_stack`, `read_code`, integer readers/writers, `read_memory_typed_address`, `memory_error`, `memory_error_message`.
  - Exec/core commands and state: `have_core_file_p`, `core_file_command`, `exec_file_attach`, `exec_file_locate_attach`, `validate_files`, `validate_exec_file`, `write_files`, `gnutarget`.
  - `thread_section_name`: helper for per-thread core note section naming (`NAME` vs `NAME/LWP`).
  - Core mapping types:
    - `core_target_mapped_file_info`: build-id plus resolved backing filename.
    - `core_mapped_file` and nested `region`: file/build-id plus mapped address regions, with `mem_ranges()` normalization.
  - Lookup/read APIs: `core_target_find_mapped_file`, `gdb_read_core_file_mappings`, `get_inferior_core_bfd`.
- Dependencies: `bfd.h`, `exec.h`, `target.h`, plus `gdbarch`, `ptid_t`, `mem_range`, `inferior`, and build-id types via included headers.
- Integration role: shared header between generic memory/core logic and architecture-aware code. Several `gdbarch` hooks in the other files feed into these corefile/memory operations.
- Risks: many APIs assume the current inferior/corefile context is already correct; several routines are error-throwing rather than status-returning; mapped-file handling mixes filename and build-id identity, so callers must not assume filenames are always present.
- Study notes: pair this with the `gdbarch` corefile hooks (`read_core_file_mappings`, `core_*`, memory-tag section helpers) to understand where architecture-specific behavior plugs into generic core support.
