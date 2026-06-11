# Research: sources/binutils-gdb/gdb/exec.c

Source group: `group-000301-41c3d2f33a20`
Grouped report: `Docs/researches/groups/group-000301-41c3d2f33a20_research.md`

## `sources/binutils-gdb/gdb/exec.c`
Purpose: executable-file target support. It opens/attaches exec files, manages executable BFD state in program spaces, exposes file-backed memory as a target, validates attach-time exec mismatches, and implements user commands like `file`, `exec-file`, and `section`.

Important symbols/configuration: `exec_target` (`target_ops` implementation), `write_files`, `exec_file_mismatch_mode` (`ask`/`warn`/`off`), `exec_file_attach`, `try_open_exec_file`, `validate_exec_file`, `build_section_table`, `section_table_xfer_memory_partial`, and `print_section_info`. `INIT_GDB_FILE(exec)` registers CLI commands and settings.

Dependencies/integration: depends on `program_space`, `inferior`, BFD/gdb_bfd, symbol loading (`symbol_file_add_main`), build-id checks, and target stack manipulation. `program_space::add_target_sections` pushes `exec_ops` into inferiors that share the space, making executable sections available through the target memory API.

Risks: file opening logic branches across local vs target filesystems, read-only vs read-write, `.exe` fallback, path canonicalization, and build-id mismatch recovery; this is easy to break on platform edges. Memory transfer helpers assume section metadata is accurate; wrong section relocation or address adjustment can yield misleading reads. The `file_command` comment notes missing rollback if symbol loading fails after exec-file changes.

Study notes: trace three clusters separately: command-level file selection (`file_command`/`exec_file_command`), program-space section ownership (`add_target_sections`/`remove_target_sections`), and file-backed memory reads (`exec_target::xfer_partial`, `section_table_*`). The attach validation path is especially useful for understanding how GDB reconciles target-discovered executables with current local symbols.
