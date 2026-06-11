# Research: sources/binutils-gdb/gdb/main.h

Source group: `group-000328-2ac3932cdb7a`
Grouped report: `Docs/researches/groups/group-000328-2ac3932cdb7a_research.md`

## `sources/binutils-gdb/gdb/main.h`
- Purpose: small public interface for `main.c`.
- Important symbols: `captured_main_args` bundles `argc/argv/interpreter_p`; `gdb_main` is the external entrypoint; exported startup-mode globals include `return_child_result`, `return_child_result_value`, `batch_silent`, `batch_flag`, and `interpreter_p`.
- Dependencies: Windows helpers `windows_get_absolute_argv0` and `windows_initialize_console` are declared here for `main.c`; `set_gdb_data_directory` is also exposed.
- Integration role: provides the minimal ABI between the outer launcher and GDB startup code, plus shared flags other subsystems inspect.
- Risks: global flags are mutable process-wide state; consumers must respect startup ordering.
- Study notes: this header is intentionally thin; most behavior lives in `main.c`.
