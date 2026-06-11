# Research: sources/binutils-gdb/gdb/python/lib/gdb/prompt.py

Source group: `group-000340-0c649aa5a24e`
Grouped report: `Docs/researches/groups/group-000340-0c649aa5a24e_research.md`

## `sources/binutils-gdb/gdb/python/lib/gdb/prompt.py`
- Purpose: library for extended-prompt substitution processing.
- Important symbols/config: `prompt_substitutions` maps escape codes like `\w`, `\f`, `\t`, `\p`, `\[`, `\]`; `_prompt_object_attr` abstracts safe attribute lookup on current frame/thread; `prompt_help()` renders dynamic help; `substitute_prompt()` parses backslash escapes with optional `{arg}`.
- Dependencies/integration/risks: depends on `gdb.selected_frame`, `gdb.selected_thread`, `gdb.parameter`, and OS cwd; malformed `{...}` syntax is silently ignored, and unknown escapes collapse to the escaped character.
