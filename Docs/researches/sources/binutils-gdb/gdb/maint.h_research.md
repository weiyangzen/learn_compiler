# Research: sources/binutils-gdb/gdb/maint.h

Source group: `group-000328-2ac3932cdb7a`
Grouped report: `Docs/researches/groups/group-000328-2ac3932cdb7a_research.md`

## `sources/binutils-gdb/gdb/maint.h`
- Purpose: declarations for maintenance utilities shared outside `maint.c`.
- Important symbols: setters `set_per_command_time`, `set_per_command_space`; `update_thread_pool_size`; RAII classes `scoped_command_stats` and `scoped_time_it`; `per_command_time`; `maint_obj_section_from_bfd_section`.
- Dependencies: `gdbsupport/run-time-clock.h`, `<chrono>`, forward declarations for `obj_section`/`objfile`.
- Integration role: gives other subsystems access to runtime-stat collection and section-wrapper lookup without exposing command-registration details.
- Risks: `scoped_command_stats` behavior depends on global toggles sampled at construction; callers should understand destructor-side logging.
- Study notes: pair this with `maint.c` for implementation details of startup/command timing.
