# Research: sources/binutils-gdb/ld/lexsup.c

Source group: `group-000496-d8107d8f61b5`
Grouped report: `Docs/researches/groups/group-000496-d8107d8f61b5_research.md`

## `sources/binutils-gdb/ld/lexsup.c`
- Purpose: command-line option parser and `--help` generator for `ld`.
- Important symbols: `ld_options[]` is the master option table, combining long/short options, help text, argument shape, and dash-handling policy; `parse_args()` builds `getopt` tables dynamically, handles emulation extension hooks, and mutates global `config`, `command_line`, `input_flags`, and `link_info`.
- Configuration handling: parses major linker modes (`-r`, `-shared`, `-pie`), script-related options, symbol policies, plugin options, dynamic-list/version-script input, map/stats/dependency output, orphan handling, relaxation, CTF, unresolved-symbol policy, and many target-neutral switches.
- Dependencies: tightly coupled to `ldlex.h` option IDs, `ldmain`/`ldlang`/`ldfile`/`ldemul` globals and APIs, BFD policy enums, plugin support, demangler, generated parser.
- Integration role: this is the primary front-end normalization layer before script parsing and main processing. It also translates some legacy/ambiguous syntax (`-G`, `-lfoo`, grouped short options, `-R` directory vs file).
- Notable behavior: `ldemul_parse_args` and `ldemul_handle_option` allow target emulations to participate; `OPTION_EXPORT_DYNAMIC_SYMBOL[_LIST]` is conditionally merged into `dynamic_list` based on output kind and symbolic options; missing `--end-group` is auto-repaired with a warning.
- Risks/study notes: dense state machine with many global side effects. Order matters: some options parse scripts immediately via `yyparse()`, some defer effects until post-loop normalization. The single-dash long-option support and ambiguity fixes are historically motivated and easy to break.
