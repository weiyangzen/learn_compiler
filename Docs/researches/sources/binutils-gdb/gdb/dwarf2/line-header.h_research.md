# Research: sources/binutils-gdb/gdb/dwarf2/line-header.h

Source group: `group-000298-7fb4471b2dcb`
Grouped report: `Docs/researches/groups/group-000298-7fb4471b2dcb_research.md`

## `sources/binutils-gdb/gdb/dwarf2/line-header.h`
- Purpose: declarations for parsed `.debug_line` header state and file table entries.
- Important symbols:
  - `dir_index`, `file_name_index`: explicitly document DWARF version-dependent base indexing.
  - `file_entry`: stores path/name metadata, source timestamps/length, and lazy symtab association.
  - `line_header`: owns version/config fields, directory/file tables, opcode metadata, statement-program bounds, and comp_dir context.
  - Helpers: `include_dir_at`, `file_name_at`, `is_valid_file_index`, `file_file_name`, `comp_dir`.
  - `dwarf_decode_line_header(...)`: parser entry point.
- Dependencies: `dwarf2/section.h`, `std::unique_ptr`, section/offset types, and forward declarations for CU/objectfile types.
- Integration role: the decoded header is the shared context consumed by `dwarf_decode_lines` and file/symtab management.
- Risks:
  - `file_entry::name` and include-dir pointers are observing only; lifetime depends on the backing `.debug_line` buffer staying valid.
  - Indexing helper correctness depends on callers respecting DWARF-version-aware APIs instead of directly indexing vectors.
- Study notes: `file_names()` is exposed only for version-agnostic iteration; random access should go through `file_name_at`.
