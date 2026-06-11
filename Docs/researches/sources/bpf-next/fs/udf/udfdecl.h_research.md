# Research: sources/bpf-next/fs/udf/udfdecl.h

Source group: `group-003680-d3a5df2c4ef6`
Grouped report: `Docs/researches/groups/group-003680-d3a5df2c4ef6_research.md`

## `sources/bpf-next/fs/udf/udfdecl.h`
- **Purpose:** UDF internal umbrella header: common includes, logging macros, constants, inline helpers, iterator structs, and cross-file function declarations.
- **Key symbols:** Logging wrappers `udf_err`, `udf_warn`, `udf_debug`; filename limits and padding; `udf_file_entry_alloc_offset()` / `udf_ext0_offset()`; `struct udf_fileident_iter`; `struct udf_vds_record`; `udf_updated_lvid()` sets LVID dirty state with assertions about open integrity mode.
- **Dependencies / integration:** Pulled into every UDF `.c` file here; it is the practical module interface layer.
- **Risks / study notes:** Helpful as a reading index: it shows which helpers live in which source file and how directory iteration / extent operations are supposed to be called.
