# Research: sources/binutils-gdb/gdb/python/py-style.c

Source group: `group-000343-dfa7057d092c`
Grouped report: `Docs/researches/groups/group-000343-dfa7057d092c_research.md`

## `sources/binutils-gdb/gdb/python/py-style.c`
- Purpose: exposes `gdb.Style`, a Python wrapper around `ui_file_style`, supporting both named CLI styles and ad hoc foreground/background/intensity styles.
- Important symbols: `style_object` stores either concrete `ui_file_style` or a cached `style_name`; `stylepy_style_from_name` introspects `show style ...` command trees; `stylepy_init` supports two constructor forms; attribute getters/setters read or mutate foreground/background/intensity; methods `escape_sequence` and `apply` produce ANSI styling.
- Dependencies: `ui-style.h`, color wrappers, CLI command lookup and execution, terminal styling state, `gdb_module` constants `INTENSITY_*`.
- Integration role: gives Python code access to the same style system used by the CLI, including live linkage for named styles that track user configuration changes.
- Risks: named-style objects are lazily re-resolved each use, so a style can become invalid later and start raising; setters for named styles mutate GDB settings via command execution strings; `stylepy_repr` calls attribute getters and string conversions, so representation can fail if style lookup fails.
- Study notes: unnamed styles store concrete color/intensity values; named styles intentionally store only the normalized style command name; `apply` checks `gdb_stdout->can_emit_style_escape()`, while `escape_sequence` checks `term_cli_styling()`.
