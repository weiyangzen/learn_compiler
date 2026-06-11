# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/corefile-no-threads.py

Source group: `group-000372-3db21322c0dd`
Grouped report: `Docs/researches/groups/group-000372-3db21322c0dd_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/corefile-no-threads.py`
Purpose: GDB Python command `modify-core-file` that corrupts selected ELF note types in-place, mainly to remove thread-related notes. Key symbols/config: ELF constants, helpers `read_field`, `read_note_name`, `invalidate_corefile_notes`, `NOTE_TYPES`, `parse_type`, `modify_core_file` command class. Dependencies/integration: uses `gdb` Python API, `struct`, `re`, `os`, manual ELF32/ELF64 parsing. Risks/study notes: only understands core ELF layouts it explicitly checks; note iteration assumes 4-byte alignment and whole-file buffering, so it is practical test tooling, not a general-purpose ELF editor.
