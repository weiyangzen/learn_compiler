# Research: sources/binutils-gdb/gdbsupport/search.h

Source group: `group-000415-88c5fdb7013b`
Grouped report: `Docs/researches/groups/group-000415-88c5fdb7013b_research.md`

## `sources/binutils-gdb/gdbsupport/search.h`
Purpose: declarations for callback-based memory search utility.

Key symbols: `SEARCH_CHUNK_SIZE`, callback typedef `target_read_memory_ftype`, declaration of `simple_search_memory`.

Dependencies/integration: depends on `function-view.h`; shared by normal code and unit tests.

Risks/study notes: callback returns `bool` rather than errno/status detail, so callers only distinguish success vs halt-on-failure.
