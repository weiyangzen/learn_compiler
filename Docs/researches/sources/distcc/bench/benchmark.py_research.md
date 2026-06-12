# Research: sources/distcc/bench/benchmark.py

## Purpose
`benchmark.py` is the benchmark suite entry point. It parses CLI options, selects projects and compiler scenarios, runs build actions, and prints or saves the final summary.

## Important APIs/Data Structures
- Imports and coordinates `Summary`, `Project`, `CompilerSpec`, `Build`, `actions`, `compiler`, and `ProjectDefs`.
- Helper functions: `error`, `list_projects`, `find_project`, and `show_help`.
- `main` manages CLI parsing, project selection, compiler scenario selection, action filtering, and output routing.

## Control Flow
Startup line-buffers stdout/stderr, parses getopt options, resolves action lists, compiler specs, repeats, and optional output path, then either lists projects or proceeds with execution. It loads project definitions via `ProjectDefs` import side effects, selects named projects or all projects, runs project-level preparation actions, then for each compiler creates a `Build` object, filters build actions, and invokes `build.build_actions`. After all runs, it prints the summary and optionally writes the same table to a file.

## Dependencies
- Standard modules `os`, `re`, `sys`, `time`, and `getopt`.
- Internal benchmark modules and the project definition catalog.

## Integration Points
- Serves as the user-facing CLI over the entire benchmark subsystem.
- Relies on `ProjectDefs` to populate the project registry and on `Summary` to render the final report.

## Risks
- Python 2 syntax and APIs make it sensitive to interpreter choice.
- Import-time side effects from `ProjectDefs` and environment requirements like `DISTCC_HOSTS` mean startup can fail in non-obvious ways.
- The benchmark framework assumes manual preparation of a distcc server fleet.

## Test/Build Signals
Primary signals are `--help`, `--list-projects`, successful benchmark execution, and a populated summary table. There are no dedicated tests in this file, so failures surface when the CLI is exercised end to end.
