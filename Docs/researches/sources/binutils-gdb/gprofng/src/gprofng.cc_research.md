# Research: sources/binutils-gdb/gprofng/src/gprofng.cc

Source group: `group-000474-394e88fc69f8`
Grouped report: `Docs/researches/groups/group-000474-394e88fc69f8_research.md`

## `sources/binutils-gdb/gprofng/src/gprofng.cc`
Top-level driver that dispatches subcommands to the real tool binaries. `Gprofng::exec_cmd` maps `(command, keyword)` pairs to executable names like `gprofng-collect-app`, `gprofng-display-text`, `gprofng-display-src`, and `gprofng-gmon`, synthesizes a `--whoami=...` identity string, and `execv`s the target; `start()` handles only a few global flags (`--help`, `--version`, `--verbose`, stub `--check`). Integration role is CLI routing for the suite; main risk is tight coupling to installed binary names/locations, including a special-case GUI search path.
