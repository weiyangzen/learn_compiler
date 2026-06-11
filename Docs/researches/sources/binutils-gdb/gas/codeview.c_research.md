# Research: sources/binutils-gdb/gas/codeview.c

Source group: `group-000171-5f0beacdfb41`
Grouped report: `Docs/researches/groups/group-000171-5f0beacdfb41_research.md`

## `sources/binutils-gdb/gas/codeview.c`
- Implements CodeView debug subsection emission for PE/COFF targets with `O_secrel` support; otherwise compiles to no-op stubs.
- Important structures: in-memory linked lists for `line`, `line_file`, `line_block`, and `source_file`; core routines `codeview_generate_asm_lineno`, `codeview_finish`, `write_string_table`, `write_checksums`, `write_lines_info`, `write_symbols_info`, plus compressed integer helpers.
- Dependencies: `as.h`, `codeview.h`, `subsegs.h`, `filenames.h`, `md5.h`, fragment/section APIs, and source-position queries via `as_where`.
- Integration role: records per-fragment source line mappings during assembly, then emits `.debug$S` with CodeView C13 subsections containing strings, file checksums, line blocks, and assembler metadata.
- Risks: file MD5 computation opens original source paths during assembly finalization; linked-list state is freed while emitting, so `codeview_finish` is one-shot; processor support is explicitly limited to i386/x86-64 and AArch64 in `target_processor`.
- Study notes: `codeview_generate_asm_lineno` groups lines by current fragment, not just by file; emitted relocations are `.secrel32` and `.secidx`, matching CodeView section-relative addressing.
