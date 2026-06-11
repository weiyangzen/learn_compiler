# Research: sources/binutils-gdb/gdb/dwarf2/line-header.c

Source group: `group-000298-7fb4471b2dcb`
Grouped report: `Docs/researches/groups/group-000298-7fb4471b2dcb_research.md`

## `sources/binutils-gdb/gdb/dwarf2/line-header.c`
- Purpose: parser and helper logic for DWARF `.debug_line` statement program headers and file/include directory tables.
- Important symbols:
  - `line_header::add_include_dir`, `add_file_name`, `file_file_name`: table population and path-resolution helpers.
  - `read_checked_initial_length_and_offset`: validates line-table header length format against the CU header and sets effective offset size.
  - `read_formatted_entries`: DWARF-5 parser for formatted directory/file tables using `DW_LNCT_*` content descriptors and `DW_FORM_*` payload forms.
  - `dwarf_decode_line_header(...)`: top-level decoder returning `line_header_up`.
  - `file_entry::symtab`: lazily creates/returns the `symtab` for a source file within a CU.
- Dependencies: unit header metadata, LEB readers, `dwarf2_per_objfile::read_line_string`, complaint/error framework, path helpers, and symbol-building APIs.
- Integration role:
  - Bridges raw `.debug_line` bytes into a structured `line_header`.
  - Supplies file path resolution and per-file symtab creation used later by the line program decoder and CU builder.
- Risks:
  - DWARF-5 formatted-entry parser ignores some forms/content types beyond current needs; unknown content types only trigger complaints.
  - Header integrity is strict: if parsed bytes do not match advertised `header_length`, decoding errors out.
  - Segment selector sizes other than zero are rejected outright.
- Study notes:
  - Indexing semantics are version-sensitive throughout: directories/files are 1-based before DWARF 5 and 0-based in DWARF 5+.
  - `file_file_name` resolves relative paths in stages: file entry dir, then CU `comp_dir`.
