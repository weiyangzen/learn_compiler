# Research: sources/binutils-gdb/gold/main.cc

Source group: `group-000437-d41193304330`
Grouped report: `Docs/researches/groups/group-000437-d41193304330_research.md`

## `sources/binutils-gdb/gold/main.cc`

Purpose: top-level `gold` linker entrypoint. It initializes locale/i18n, expands `@file` arguments, installs global error/options/timer state, builds the major linker subsystems, queues work, runs the work queue, emits optional reports/stats, and determines final exit status.

- Important symbols/configuration:
  - `main(int argc, char** argv)`: full process orchestration.
  - `collect_argv` / `write_debug_script`: `#ifdef DEBUG` helpers that dump a replay shell script to `/tmp/ld-run-<output>.sh`; compiled out in non-debug builds.
  - `Command_line::process`: parses CLI before most subsystem construction.
  - `set_parameters_errors`, `set_parameters_timer`, `set_parameters_options`: publish global process state through `parameters`.
  - Feature-gated runtime stats via `options().stats()`, including `mallinfo`/`mallinfo2` when available.
  - Compatibility tweak: when `-r`/relocatable output is selected, version script info is cleared.
- Dependencies:
  - Core orchestration touches `Errors`, `Command_line`, `Timer`, `Mapfile`, `Workqueue`, `Input_objects`, `Garbage_collection`, `Icf`, `Symbol_table`, `Layout`, `Dirsearch`, plugins, and global `parameters`.
  - Relies on libiberty `expandargv` and gettext setup (`bindtextdomain`, `textdomain`).
- Integration role:
  - This is the handoff point from command-line parsing into the linker pipeline.
  - It wires option-dependent features into shared objects before `queue_initial_tasks(...)` and `workqueue.process(0)`.
  - Post-link reporting also originates here: output format printing, stats, symbol counts, cref, warnings-as-errors, and final `gold_exit`.
- Risks:
  - Heavy use of global mutable state via `parameters` means order of initialization matters.
  - `write_debug_script` writes to a hard-coded `/tmp` path in debug builds; safe for debugging, but intentionally not production-oriented.
  - Map file lifecycle is manual; early returns are avoided here, but ownership is still non-RAII.
  - `--noinhibit-exec` can force success despite accumulated errors, matching GNU ld but potentially surprising during diagnosis.
- Study notes:
  - Read this file as the control-flow map for the rest of `gold`.
  - The visible phase split is: parse/setup -> queue initial tasks -> process work queue -> emit reports -> decide exit.
  - The stats block also reveals which subsystems expose internal accounting hooks.
