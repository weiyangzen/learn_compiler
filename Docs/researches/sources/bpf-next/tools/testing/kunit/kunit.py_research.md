# Research: sources/bpf-next/tools/testing/kunit/kunit.py

Source group: `group-004570-fe1b5b765bf7`
Grouped report: `Docs/researches/groups/group-004570-fe1b5b765bf7_research.md`

## `sources/bpf-next/tools/testing/kunit/kunit.py`
- Purpose: Python CLI front-end for configure/build/execute/parse KUnit workflows.
- Important symbols: request/result dataclasses (`KunitConfigRequest`, `KunitBuildRequest`, `KunitExecRequest`, `KunitRequest`, `KunitResult`), status enum `KunitStatus`, command handlers `run_handler`/`config_handler`/`build_handler`/`exec_handler`/`parse_handler`, and orchestration functions `config_tests`, `build_tests`, `exec_tests`, `parse_tests`, `run_tests`.
- Dependencies/integration: delegates kernel/build/run mechanics to `kunit_kernel.LinuxSourceTree`, parsing to `kunit_parser`, JSON export to `kunit_json`, and terminal output to `kunit_printer`; argparse subcommands expose the whole stack.
- Integration role: this is the stable CLI boundary. It normalizes arguments, constructs a source-tree object, chooses the workflow stage, and maps parser/build outcomes into process exit codes.
- Risks: `_list_tests()` is brittle: it calls `extract_tap_lines(output)` but then returns a regex-filtered pass over `output`, not over the extracted TAP lines, so behavior depends on the raw kernel-output iterator shape. Hidden argument rewriting in `massage_argv()` is deliberate but non-obvious.
- Study notes: `run` is config+build+exec+parse; `exec` assumes an already built tree; `parse` is the only subcommand that does not require a kernel tree. `get_default_jobs()` is careful about Python version and platform differences.
