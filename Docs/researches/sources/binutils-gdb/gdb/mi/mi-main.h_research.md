# Research: sources/binutils-gdb/gdb/mi/mi-main.h

Source group: `group-000330-12dbb28d654a`
Grouped report: `Docs/researches/groups/group-000330-12dbb28d654a_research.md`

## `sources/binutils-gdb/gdb/mi/mi-main.h`
- Purpose: small public MI-internal header exposing execution helpers and shared MI state.
- Important symbols/config: declares `mi_load_progress`, `mi_print_timing_maybe`, `mi_async_p`, `mi_execute_cli_command`, breakpoint-output compatibility commands, and `mi_parse_thread_group_id`.
- Dependencies: depends only on `ui_file` and external MI/global notification state.
- Integration role: provides the minimal surface other GDB code can call to emit MI progress/timing or reuse MI parsing helpers without including `mi-main.c`.
- Risks: `mi_suppress_notification` is a global suppression bundle, so callers must treat it as ambient interpreter state rather than per-command local data.
- Study notes: read this with `mi-main.c`; nearly every declaration here corresponds to interpreter-facing cross-module hooks.
