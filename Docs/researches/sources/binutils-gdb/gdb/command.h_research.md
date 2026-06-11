# Research: sources/binutils-gdb/gdb/command.h

Source group: `group-000289-985783d0fdab`
Grouped report: `Docs/researches/groups/group-000289-985783d0fdab_research.md`

## `sources/binutils-gdb/gdb/command.h`
- Purpose: central public header for defining GDB commands, settings, completion, repetition behavior, and set/show registration.
- Important symbols: `command_class` and `var_types` classify commands/settings; `literal_def` describes accepted numeric aliases like `unlimited`; `setting` is the type-erased getter/setter wrapper used by set/show infrastructure; `cmd_list_element` APIs (`add_cmd`, `add_prefix_cmd`, `lookup_cmd*`, `set_cmd_completer`, `execute_cmd_pre_hook/post_hook`) define command-tree mechanics; the many `add_setshow_*_cmd` overloads are the main registration surface.
- Dependencies: uses `scoped_restore`, `ui_file_style::color`, `completion_tracker`, `auto_boolean`, and other core CLI types.
- Integration role: this is the glue header connecting command registration, setting storage, completion, scripting hooks, and CLI help. Most files in this subset depend on it either directly or through helpers.
- Risks: `setting` uses erased function pointers and `void *` backing storage; safety depends on matching `var_types` and template instantiations correctly. Many APIs return raw `cmd_list_element *` and expect command lists/prefix links to remain valid globally.
- Study notes: `setting::set` reports whether the effective value changed by comparing old vs new after any setter callback, which supports change notifications. The overload set for `add_setshow_*` supports both direct variable storage and custom getter/setter-backed settings.
