# Research: sources/bpf-next/tools/lib/subcmd/help.c

Source group: `group-004430-7b1fd952778e`
Grouped report: `Docs/researches/groups/group-004430-7b1fd952778e_research.md`

## `sources/bpf-next/tools/lib/subcmd/help.c`
Purpose: discovers available subcommands on disk, deduplicates/sorts them, and prints formatted help listings. Important symbols: `struct cmdnames` manipulators (`add_cmdname`, `clean_cmdnames`, `uniq`, `exclude_cmds`), directory scan `list_commands_in_dir()`, and output helpers `pretty_print_string_list()` / `list_commands()`. Dependencies/integration: uses `get_argv_exec_path()` from exec-cmd, `subcmd-util` alloc helpers, and terminal sizing via env or `ioctl(TIOCGWINSZ)`. Risks/study notes: `list_commands_in_dir()` appends entry names onto a single growing buffer without resetting to the base directory prefix each iteration, which looks like a real path-construction bug after the first file.
