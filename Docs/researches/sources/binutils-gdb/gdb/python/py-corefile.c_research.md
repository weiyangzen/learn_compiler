# Research: sources/binutils-gdb/gdb/python/py-corefile.c

Source group: `group-000341-4c406579dad9`
Grouped report: `Docs/researches/groups/group-000341-4c406579dad9_research.md`

## `sources/binutils-gdb/gdb/python/py-corefile.c`
- Implements `gdb.Corefile`, `gdb.CorefileMappedFile`, and `gdb.CorefileMappedFileRegion`, with caching per inferior and invalidation on corefile change or inferior deletion.
- Important symbols: `corefile_object`, registry key `cfpy_inferior_corefile_data_key`, `gdbpy_core_file_from_inferior`, validity helper `cfpy_corefile_object_is_valid`, lazy cache `mapped_files`, observer callback `cfpy_corefile_changed`.
- Dependencies: inferior/progspace/corefile APIs, core mapping reader `gdb_read_core_file_mappings`, event emission, dict-wrapper support.
- Integration role: provides Python access to loaded corefile identity and mapping metadata, and emits `corefile_changed`.
- Risks/study notes: mapped-file data is cached per `Corefile` object; once invalidated the object remains but becomes unusable. Method docstring says “list of tuples”, but implementation returns tuples of typed objects, so docs and ABI surface are slightly out of sync.
