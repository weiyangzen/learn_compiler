# Research: sources/binutils-gdb/binutils/windres.c

Source group: `group-000165-0fb2d7495290`
Grouped report: `Docs/researches/groups/group-000165-0fb2d7495290_research.md`

## `sources/binutils-gdb/binutils/windres.c`
Purpose: main driver for converting Windows resources among RC, RES, and COFF forms. Key symbols/config: format enums/maps, include-dir list, resource-tree allocators, resource ID helpers, `define_resource`/`define_standard_resource`, resource sorting, format sniffing (`format_from_filename`), CLI parsing in `main`, and endian-aware BFD helpers (`windres_put_*`, `windres_get_*`, `set_windres_bfd*`). Integration/deps: depends on BFD, `windres.h`, parser/writer backends, and shared `winduni`/`windint` types; it also exports common utilities consumed by other resource modules. Risks/study: format detection is heuristic and short-file handling is weak, shell/preprocessor argument quoting is ad hoc, and the file mixes CLI logic with shared library-like helpers.
