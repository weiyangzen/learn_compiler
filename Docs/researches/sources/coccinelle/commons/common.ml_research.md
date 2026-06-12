# Research: sources/coccinelle/commons/common.ml

## Purpose
`common.ml` is the central utility module for the Coccinelle `commons` library. It aggregates a large prelude plus helpers for logging, profiling, testing, random generation, marshalling, command-line handling, filesystem/process utilities, parsing support, scoped environments, simple data structures, graph helpers, and top-level program boilerplate. The file is intentionally monolithic so scripts can depend on a single OCaml source instead of a larger dependency graph.

## Important APIs/data structures
- Core exceptions and control helpers: `Timeout`, `UnixExit`, `Todo`, `Impossible`, `WrongFormat`, `(+>)`, `finalize`, `unwind_protect`, `save_excursion`, `memoized`, `once`.
- Logging/profiling globals: `debugger`, `_tab_level_print`, `_prefix_pr`, `_chan_pr2`, `verbose_level`, `profile`, `_profile_table`.
- Test and regression structures: `score_result`, `score`, `score_list`, `example*`, `assert_equal`, `regression_testing`, `regression_testing_vs`, `total_scores`.
- Generator/test helpers: `'a gen`, `ig`, `lg`, `pg`, `laws`, `laws2`.
- Data structures: list/set/assoc/hash/stack/tree/graph aliases plus `shared_variable_hook`, `olist`, `dll`, and bounded-cache tuples.
- Parsing/scope support: `parse_info`, `scoped_env`, `scoped_h_env`.

## Control flow
- The file starts with a prelude of dependency-breaking primitives, then layers logging, profiling, tests, generators, persistence, numeric/string/list utilities, process/filesystem helpers, and specialized support near the end.
- Logging APIs (`pr`, `pr2`, `indent_do`) share mutable indentation and optional file-backed stderr mirroring.
- Profiling wraps user callbacks with `Unix.gettimeofday`, accumulates per-category totals in `_profile_table`, and emits diagnostics from `profile_diagnostic`.
- Command-line helpers separate option parsing from action dispatch: `parse_options` collects residual args, `options_of_actions` maps action specs to `Arg.Unit` setters, and `do_action` invokes the selected callback.
- Cache helpers marshal computed values to disk. The “robust” variants also persist dependency metadata and recompute when dependencies or cache state diverge.
- Timeout helpers install signal/alarm-based wrappers and rely on callers not swallowing `Timeout`.
- Temporary-file management records created paths in `_temp_files_created`; `erase_temp_files` removes them unless `save_tmp_files` is set.
- `main_boilerplate` is the top-level orchestration path: it installs a SIGINT handler, enables debugger mode if `-debugger` is present, runs the user callback in a `Format` box, then always prints profiling data, erases temp files, and clears one-shot logs.

## Dependencies
- Heavy use of OCaml stdlib modules: `List`, `Array`, `Buffer`, `Format`, `Marshal`, `Random`, `Unix`, `Sys`, `Arg`, `Gc`, `Filename`, `Hashtbl`.
- Regex features depend on `Str`.
- Value dumping depends on `Dumper.dump`.
- `IntMap`/`IntIntMap` use `Stdcompat.Stdlib.compare`, implying compatibility shims outside this file.
- Some shell-backed helpers assume external commands such as `md5sum`, `dot`, `gv`, and user programs invoked through `Sys.command` or `Unix.system`.

## Integration points
- Other modules can `open Common` and gain broad access to shared helpers and types such as `filename`, logging, profiling, scoped environments, and collection utilities.
- `ograph_*` modules integrate with `Common.filename`, `Common.spf`, and `Common.with_open_outfile`.
- Programs use `main_boilerplate`, option/action helpers, and regression-testing APIs as application scaffolding.
- `execute_and_show_progress` is a hook point delegated to `common_extra`-style modules through `_execute_and_show_progress_func`.

## Risks
- The file is highly stateful: many refs and global tables affect behavior across unrelated callers.
- Monolithic scope increases accidental coupling and makes it easy for changes to break scripts depending on undocumented side effects.
- Several helpers intentionally raise on malformed input (`take`, `drop`, tuple/list conversions, graph/scope operations), so callers must defend against partial functions.
- Timeout and `UnixExit` correctness depends on downstream code not using blanket exception handlers.
- Shell-based helpers inherit quoting, portability, and tool-availability risks.
- Some implementations are naive or expensive, eg `randomize_list` generates all permutations, many set/graph helpers use lists, and `check_stack_size` deliberately burns deep recursion.

## Test/build signals
- The file embeds many inline assertions via `example`, `example3`, and `assert_equal`, indicating it is expected to self-check during load or targeted test runs.
- `readme.txt` identifies this file as part of the standalone `common.cma` library with optional split-out companion libraries.
- The interface documents module initialization side effects: random seeding and GC stack-limit adjustment occur at load time.
