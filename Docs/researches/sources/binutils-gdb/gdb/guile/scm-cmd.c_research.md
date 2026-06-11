# Research: sources/binutils-gdb/gdb/guile/scm-cmd.c

Source group: `group-000314-97efac4c7947`
Grouped report: `Docs/researches/groups/group-000314-97efac4c7947_research.md`

## `sources/binutils-gdb/gdb/guile/scm-cmd.c`
- Purpose: implements Scheme-defined CLI commands as `<gdb:command>` smobs, again with make/register separation to avoid constructor side effects.
- Important symbols: `command_smob` holds canonicalized command name, prefix metadata, doc, `invoke` and `complete` procedures, subcommand list for prefixes, and `cmd_list_element *`; `cmdscm_completers[]` maps exported `COMPLETE_*` constants to native completer functions.
- Dependencies/integration: uses CLI registration APIs (`add_cmd`, `add_prefix_cmd`, `add_basic_prefix_cmd`, `add_show_prefix_cmd`), command parsing via `lookup_cmd_1`, and Guile safe-call wrappers for invocation/completion.
- Risks/study notes: completion handling is permissive but fragile around user return types; iterator completion loop appears suspicious because it breaks on successful `cmdscm_add_completion` instead of continuing, so the iterator path deserves close review; GC protection relies on command destroyer callbacks to release context-backed smobs.
