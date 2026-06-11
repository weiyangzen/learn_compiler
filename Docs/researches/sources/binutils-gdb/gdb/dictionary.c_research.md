# Research: sources/binutils-gdb/gdb/dictionary.c

Source group: `group-000295-61e662afa730`
Grouped report: `Docs/researches/groups/group-000295-61e662afa730_research.md`

## `sources/binutils-gdb/gdb/dictionary.c`
Purpose: implements GDB’s symbol-name dictionary infrastructure, including per-language dictionaries and multi-language wrappers. Important pieces are the internal vtable `dict_vector`, four concrete implementations (`DICT_HASHED`, `DICT_HASHED_EXPANDABLE`, `DICT_LINEAR`, `DICT_LINEAR_EXPANDABLE`), iterators/match iterators, language-aware hashing via `language_defn::search_name_hash`, and `multidictionary` support that splits symbols by `enum language`. Dependencies include symbol/buildsym data structures, lookup-name matching APIs, language definitions, obstacks, and `unordered_map`. Integration role: this is a core symbol-table lookup engine used to store and query symbols efficiently while preserving language-specific name matching semantics. Risks/study notes: hashed dictionaries require symbol language and dictionary language to match; fixed-size variants assume immutable population; expandable hashed tables rehash by reinserting `hash_next` chains, so symbol link fields are part of storage mechanics; Ada gets special hash behavior to normalize encoded names and task-body suffixes.
