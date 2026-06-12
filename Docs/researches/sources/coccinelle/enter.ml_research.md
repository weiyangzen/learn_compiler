# Research: sources/coccinelle/enter.ml

## Purpose
This is the main `spatch` command-line driver. It parses options, selects files, configures runtime state, dispatches test or action modes, runs the semantic patch engine, manages iteration, and handles output generation.

## Important APIs/Data Structures
- Many global refs track CLI state: semantic patch path, output mode, directory mode, test mode, distribution, temporary directories, and compare-with-expected behavior.
- Profile definitions (`very_quiet_profile`, `quiet_profile`, `testing_profile`, `debug_profile`, `pad_profile`) batch-toggle dozens of refs across subsystems.
- `short_options`, `other_options`, `all_options`, and parsing helpers define the CLI surface.
- `scanner_to_interpreter` maps `Flag.scanner` to file-selection strategies.
- `read_file_groups`, `main_action`, `generate_outfiles`, `main`, `main_with_better_error_report`, and `reinitialize` are the key operational functions.

## Control Flow
`main` normalizes arguments from command line, config files, and `.cocci` embedded options, parses them in precedence order, initializes include paths and builtins, checks mutually exclusive parallel/distribution modes, and dispatches either test mode, internal action mode, or normal semantic-patch execution. `main_action` handles the core workflow: parse the semantic patch with `Cocci.pre_engine`, compute input file groups through directory walking, scanners, or kbuild metadata, filter/partition work for distribution or parmap, invoke `Cocci.full_engine` per file group, merge results, run `Cocci.post_engine`, possibly iterate using `Iteration.get_pending_instance`, and finally emit outputs or diffs through `generate_outfiles`. `main_with_better_error_report` wraps this with friendlier exception reporting, while `reinitialize` resets global state for OCaml embedding.

## Dependencies
This file depends on almost every major subsystem in the assigned subset: `Flag_cocci`, `Flag`, `Flag_matcher`, `Iteration`, `Kbuild`, `Testing`, `Cocci`, `Cocciconfig`, include management, scanners (`Glimpse`, `IdUtils`, `CocciGrep`, `Git_grep`, `Patch_diff`), OCaml/Python scripting support, and `Parmap` for multiprocessing. It is the central integration nexus.

## Integration Points
`sources/coccinelle/main.ml` calls `main_with_better_error_report`, making this the effective application frontend. CLI options write directly into global flag modules such as `flag_cocci.ml`, `globals/flag.ml`, and `engine/flag_matcher.ml`. Iteration support relies on `globals/iteration.ml`, and fresh-variable stdin handling cooperates with `postprocess_transinfo.ml` by redirecting `.var` files.

## Risks
The heavy use of global mutable refs makes behavior order-dependent and difficult to isolate in tests. Error handling differs between single-file and directory/file-group modes, so failures can either abort or be downgraded to per-file errors. Parallel execution redirects stdout/stderr into temporary files and later replays them, which is practical but complex. File-copy output logic uses shell commands and can fail for path or environment reasons outside the OCaml type system.

## Test/Build Signals
This file exposes built-in test modes (`--test`, `--ctestall`, `--cpptestall`, `--testall`, spacing checks, regression modes), which is a strong signal that the main CLI is meant to drive automated validation. `install.txt` also documents `make check` and many runtime dependencies that this driver expects to find.
