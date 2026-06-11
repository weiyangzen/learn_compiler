# Research: sources/binutils-gdb/binutils/resrc.c

Source group: `group-000162-12f4bb094aea`
Grouped report: `Docs/researches/groups/group-000162-12f4bb094aea_research.md`

## `sources/binutils-gdb/binutils/resrc.c`
- Purpose: RC-text frontend/backend for `windres`: preprocess and parse `.rc` files into internal resources, and pretty-print internal resources back to RC syntax.
- Important symbols: preprocessing/input pipeline `run_cmd()`, `open_input_stream()`, `look_for_default()`, `read_rc_file()`, parser hooks `yyerror()`/`rcparse_warning()`, large `define_*` family for resource construction, `rcdata_render_as_buffer()`/`rcdata_copy()`, and RC emitters `write_rc_directory()`/`write_rc_resource()` plus per-type writers.
- Dependencies: external parser/lexer (`yyparse`, `rcparse_*`), search/path helpers like `open_file_search()` and `windres_add_include_dir()`, `windres.h` resource constructors, safe ctype, `pexecute`/`pwait` or `popen`.
- Integration role: user-facing resource format bridge; also handles file-based imports for icons, cursors, bitmaps, fonts, message tables, and converts those formats into the shared internal resource tree.
- Risks and study notes: heavily global-state-driven (`resources`, `rc_filename`, counters, pipes), so not reentrant; command splitting in `run_cmd()` is simplistic; several visible bugs stand out: `define_group_cursor_rcdata()` creates the resource under `RT_GROUP_ICON` instead of `RT_GROUP_CURSOR`, `define_cursor_rcdata()` uses `data + BIN_CURSOR_SIZE` instead of `pb_data + BIN_CURSOR_SIZE`, and `define_fontdir_rcdata()` does byte-offset math through a typed pointer; writer side emits comments for metadata RC syntax cannot faithfully encode.
