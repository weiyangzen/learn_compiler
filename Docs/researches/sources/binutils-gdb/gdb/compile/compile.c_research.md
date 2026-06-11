# Research: sources/binutils-gdb/gdb/compile/compile.c

Source group: `group-000290-0007e1856059`
Grouped report: `Docs/researches/groups/group-000290-0007e1856059_research.md`

## `sources/binutils-gdb/gdb/compile/compile.c`
- Purpose: top-level implementation of GDB’s `compile` command family, end-to-end from CLI parsing through source generation, libcc1 compilation, object loading, and inferior execution.
- Important symbols/config: `compile_debug`; `compile_args` default flags (`-O0 -gdwarf-4 -fPIE -Wall -Wno-unused-but-set-variable -Wno-unused-variable -fno-stack-protector`); optional `compile_gcc`; temp files under `/tmp/gdbobj-*`; `compile code/file/print` commands and their completers.
- Core flow: `eval_compile_command` calls `compile_to_object`, then `compile_object_load`, then `compile_object_run`. `compile_to_object` picks language-specific context and program synthesis (`c_*` / `cplus_*`), merges architecture/producer/language/user compiler flags, writes the temporary source, and asks the plug-in to compile it.
- Build/config behavior: `HAVE_COMPILE` gates the whole feature; libcc1 protocol version controls `set_verbose`, driver filename, triplet regex, and old/new `set_arguments`/`compile` call forms.
- Integration role: orchestration layer for all compile subsystem pieces plus CLI registration in `INIT_GDB_FILE`.
- Risks/study notes: only C and C++ are supported here; `compile print` can recursively retry with `COMPILE_I_PRINT_VALUE_SCOPE`; tempdir cleanup shells out to `rm -rf`; producer-option reuse is filtered only lightly (`-fpreprocessed` stripped).
