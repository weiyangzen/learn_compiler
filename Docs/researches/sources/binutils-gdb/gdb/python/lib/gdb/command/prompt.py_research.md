# Research: sources/binutils-gdb/gdb/python/lib/gdb/command/prompt.py

Source group: `group-000340-0c649aa5a24e`
Grouped report: `Docs/researches/groups/group-000340-0c649aa5a24e_research.md`

## `sources/binutils-gdb/gdb/python/lib/gdb/command/prompt.py`
- Purpose: exposes `set/show extended-prompt` as a `gdb.Parameter` that rewrites the prompt using `gdb.prompt` substitutions.
- Important symbols/config: `_ExtendedPrompt` stores raw `value`, lazily installs `gdb.prompt_hook` on first set, and extends its help text with `gdb.prompt.prompt_help()`.
- Dependencies/integration/risks: depends on `gdb.prompt.substitute_prompt`; once the hook is installed it remains active, returning `None` when unset to fall back to default prompt behavior.
