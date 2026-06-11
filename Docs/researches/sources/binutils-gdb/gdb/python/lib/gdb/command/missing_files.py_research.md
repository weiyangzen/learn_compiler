# Research: sources/binutils-gdb/gdb/python/lib/gdb/command/missing_files.py

Source group: `group-000340-0c649aa5a24e`
Grouped report: `Docs/researches/groups/group-000340-0c649aa5a24e_research.md`

## `sources/binutils-gdb/gdb/python/lib/gdb/command/missing_files.py`
- Purpose: defines `info/enable/disable missing-{debug,objfile}-handler` commands for inspecting and toggling Python-visible missing-file handlers across global and progspace loci.
- Important symbols/config: `validate_regexp`, `parse_missing_file_command_args`, `InfoMissingFileHandlers`, `do_enable_handler`, and per-type command classes; command names are generated from `handler_type` (`debug`, `objfile`) and registered at import time.
- Dependencies/integration/risks: depends on `gdb.missing_file_handlers`, `progspace.missing_file_handlers`, `gdb._filter_missing_file_handlers`, `gdb.Style("filename")`; regexes are matched with `re.match` semantics, so filtering is prefix-based unless callers anchor explicitly, and the current progspace can be listed twice when `progspace` and filename regexes both match.
