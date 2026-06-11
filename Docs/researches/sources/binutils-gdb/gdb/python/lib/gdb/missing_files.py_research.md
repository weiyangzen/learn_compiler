# Research: sources/binutils-gdb/gdb/python/lib/gdb/missing_files.py

Source group: `group-000340-0c649aa5a24e`
Grouped report: `Docs/researches/groups/group-000340-0c649aa5a24e_research.md`

## `sources/binutils-gdb/gdb/python/lib/gdb/missing_files.py`
- Purpose: generic support for Python missing-file handlers, including name validation and registration.
- Important symbols/config: compatibility shims for `isascii`/`isalnum` on old Python; `_validate_name` enforces ASCII alnum plus `_`/`-`; `MissingFileHandler` provides validated `name` and boolean `enabled`; `register_handler` inserts `(handler_type, handler)` tuples into `locus.missing_file_handlers`.
- Dependencies/integration/risks: accepts only `handler_type in {"debug","objfile"}` and only global or `gdb.Progspace` loci; uniqueness is per `(type,name)` within a locus, and handler interface checks are shallow (`name`, `enabled`, callable `__call__` only).
