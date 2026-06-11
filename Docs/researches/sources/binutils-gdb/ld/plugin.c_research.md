# Research: sources/binutils-gdb/ld/plugin.c

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/plugin.c`
GNU `ld`’s plugin runtime and LTO bridge. Key symbols/types are `plugin_t`, `plugin_input_file_t`, `plugin_load_plugins`, `plugin_object_p`, `get_symbols[_v2]`, and `plugin_notice`; it depends on BFD, linker callbacks, `plugin-api.h`, dynamic loading, and optional `mmap`. Integration role is claiming IR inputs, synthesizing dummy BFDs, exposing file/symbol callbacks to plugins, and translating linker state into plugin resolution classes. Main risks are mutable global state, tricky fd/`mmap` ownership, archive-member edge cases, and subtle ELF visibility/wrapping heuristics.
