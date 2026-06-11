# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-corefile.py

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-corefile.py`
Corefile-focused GDB Python script that adds custom commands for mapped-file display, build-id comparison, main-executable validation, and event capture. Key symbols are `Mapping`, `info_proc_mappings`, `ShowBuildIds`, `CheckMainExec`, and the `events` prefix/subcommands; dependencies are `gdb`, `pathlib`, `gdb.selected_inferior().corefile`, `mapped_files()`, objfiles, styles, and `gdb.events.{corefile_changed,exited}`. Risks/study notes: output is pointer-size sensitive, path equality is normalized via `Path.resolve()`, and correctness assumes a core file is already loaded and build IDs are present.
