# Research: sources/binutils-gdb/gprofng/src/checks.cc

Source group: `group-000472-8c8043b32979`
Grouped report: `Docs/researches/groups/group-000472-8c8043b32979_research.md`

## `sources/binutils-gdb/gprofng/src/checks.cc`
- Purpose: validates the requested collection target and runtime environment before profiling starts, including ELF architecture checks and Java launcher discovery.
- Important symbols/config: `collect::check_target()` rewrites the final argv for native, jar, or class targets; `check_executable()` classifies targets; `check_executable_arch()` enforces architecture and dynamic-linking requirements; `find_java()` probes `-j`, `JDK_HOME`, `JAVA_PATH`, `PATH`, and `/usr/java`; `validate_config()`/`validate_java()` shell out to helper tools.
- Dependencies/integration: depends on `Elf`, `Coll_Ctrl` state (`cc`), utility/i18n helpers, `collect.h`, and system calls like `access`, `uname`, and `system`; this is the front gate for collector launch.
- Risks/study notes: target type detection for `.jar`/`.class` is suffix-based; `check_target()` mutates `argv[targ_index]` when stripping `.class`; validation helpers build shell command strings and call `system()`, so quoting/injection depends on trusted inputs.
