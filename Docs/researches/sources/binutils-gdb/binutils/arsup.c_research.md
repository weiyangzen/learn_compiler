# Research: sources/binutils-gdb/binutils/arsup.c

Source group: `group-000154-aadc342d3636`
Grouped report: `Docs/researches/groups/group-000154-aadc342d3636_research.md`

## `sources/binutils-gdb/binutils/arsup.c`
- Purpose: MRI-compatibility support layer used by the parser/command interpreter behind `ar -M`; provides archive open/save/list/add/delete/replace/extract primitives over a mutable in-memory archive chain.
- Important symbols/configuration: stateful globals `obfd`, `real_name`, `temp_name`, `temp_fd`, `outfile`; dispatcher `map_over_list`; command entry points `ar_open`, `ar_addlib`, `ar_addmod`, `ar_delete`, `ar_replace`, `ar_extract`, `ar_save`, `ar_end`, plus interaction helpers `prompt` and `maybequit`.
- Dependencies: BFD archive APIs, `open_inarch`/`extract_file` from `ar.c`, `filenames.h`, `bucomm`/`libiberty` temp-file and rename helpers, and `struct list` from `arsup.h`.
- Integration role: bridges the MRI parser (`yyparse`) to the same BFD archive-manipulation substrate used by regular `ar`, but keeps its own open-output-archive state and command semantics.
- Risks/study notes: strongly stateful and not reentrant; several paths print errors and continue/exit via `maybequit` rather than structured return values; archive ordering is mostly front-insertion; `ar_open` copies existing archive members into `obfd->archive_head` directly, so ownership/lifetime is subtle.
