# Research: sources/binutils-gdb/gdb/python/py-cmd.c

Source group: `group-000341-4c406579dad9`
Grouped report: `Docs/researches/groups/group-000341-4c406579dad9_research.md`

## `sources/binutils-gdb/gdb/python/py-cmd.c`
- Implements `gdb.Command`, allowing Python objects to register GDB CLI commands and optional completion behavior.
- Important pieces: `cmdpy_object`, completer table `completers[]`, `cmdpy_function` dispatch to Python `invoke`, `cmdpy_completer_helper`, `gdbpy_parse_command_name`, `cmdpy_init`, and utility `gdbpy_string_to_argv`.
- Dependencies: CLI command decode/registration, completer API, charset conversion, docstring cleanup helpers, Python attribute lookups for `invoke` and `complete`.
- Integration role: bridges Python subclasses into GDB’s command tree, including multiword commands and prefix-command support.
- Risks/study notes: completion may call Python twice for TAB completion because break-char discovery and actual completion are separate passes. Prefix commands without `invoke` fall back to native prefix behavior, which changes UX semantics.
