# Research: sources/binutils-gdb/gdb/dwarf2/file-and-dir.h

Source group: `group-000297-b183c41e273d`
Grouped report: `Docs/researches/groups/group-000297-b183c41e273d_research.md`

## `sources/binutils-gdb/gdb/dwarf2/file-and-dir.h`
Purpose: defines a small helper object for managing DWARF source filename plus compilation directory, including lazy fullname resolution and optional interning. Important symbols: `file_and_directory`, methods `is_unknown`, `set_comp_dir`, `get_comp_dir`, `intern_comp_dir`, `get_name`, `set_name`, `get_fullname`, `forget_fullname`. Dependencies: objfile string interning and source-path rewriting (`find_source_or_rewrite`). Integration role: encapsulates unstable ownership between raw DWARF string pointers and computed/rewritten storage during source-file handling. Risks: `get_comp_dir` may return a pointer that changes after move/interning; callers needing stable storage must use `intern_comp_dir`. Study notes: the type distinguishes raw DWARF attribute strings from computed storage, which avoids unnecessary copying until path rewriting is needed.
