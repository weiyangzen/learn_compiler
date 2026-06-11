# Research: sources/elfutils/src/stack.c

Source group: `group-004720-4dd92a059c80`
Grouped report: `Docs/researches/groups/group-004720-4dd92a059c80_research.md`

## `sources/elfutils/src/stack.c`
- Purpose: implements a `gstack`/`pstack`-style unwinder for a live process or core file, using `libdwfl` to enumerate threads and frames and optionally enrich output with symbols, DWARF names, inline frames, build IDs, module paths, and source locations.
- Important symbols/configuration: CLI state lives in globals such as `pid`, `core`, `exec`, `debuginfo_path`, `sysroot`, `show_*` booleans, and `maxframes`; `proc_callbacks` and `core_callbacks` select process-vs-core lookup; `frame_callback()` collects raw PCs into `struct frames`; `print_frames()` resolves and renders them.
- Dependencies: `libdwfl`, `libelf`, and `libdw`; optional demangling under `USE_DEMANGLE`; `dwfl_linux_proc_*` and `dwfl_core_file_*` APIs provide attachment/reporting.
- Integration role: `parse_opt()` does substantial setup work, including opening a core, creating the `Dwfl`, reporting modules, attaching to the target, and validating mutually exclusive modes before `main()` performs module listing or backtrace rendering.
- Risks: `get_addr_width()` caches one width globally, so formatting assumes a single address class for the entire run; `-p` is parsed as a process ID, but with `-1` the same variable is later passed to `dwfl_getthread_frames()` as a thread ID, which is semantically awkward and user-facing messages reflect that mismatch; `show_inlines` depends on DWARF scope recovery and silently degrades when `die` lookup fails.
- Study notes: inline expansion uses `dwarf_getscopes_die()` and prints the real frame first, then synthetic `"inline"` frames upward; `show_source` prefers `DW_AT_call_*` data for inline frames and falls back to `dwfl_module_getsrc()` for normal frames; exit status distinguishes clean success, partial/non-fatal errors, fatal failure, and argument misuse.
