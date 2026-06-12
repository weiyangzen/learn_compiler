# Research: sources/coccinelle/testing.ml

## Purpose
- This module is the concrete regression-test harness for Coccinelle: it runs semantic patches on fixture files, captures output, compares generated results, and aggregates scores.
- It also doubles as a debugging entry point for parser- and dependency-oriented checks, not just golden-output regression runs.

## Important APIs/Data Structures
- Defines record types `redirected_output, regression_information` for redirected output state and regression summaries.
- Core functions include `out_suffix, flush_scripts_output, begin_redirect_output, end_redirect_output, test_loop, test_with_output_redirected, adjust_extension, testone, prepare_error_message, add_file_to_score, print_test_name, print_regression_information, testall_bis_helper, testall_bis_with_score, ctestall, cpptestall`.
- Notable state carriers are the temporary output redirect bundle, score tables, failed/unfailed test lists, pending iteration state, and basename-based filename conventions.

## Control Flow
- Single-test execution flows through `testone`, which derives the `.cocci` and source filenames from a basename, calls `test_with_output_redirected`, then compares generated output against `.res` and optional `.stdout` expectations.
- `test_loop` wraps the engine cycle `Cocci.pre_engine -> Cocci.full_engine -> Cocci.post_engine` and recursively re-enters when `Iteration.get_pending_instance()` reports additional virtual-rule work.
- Bulk regression flow is assembled by helper functions that glob expected results, run tests, classify outcomes into score buckets, and finally print summarized pass/fail information.

## Dependencies
- Imports and uses `Common, Unix, Pycocci, Cocci, Iteration, Postprocess_transinfo, Flag_cocci, Flag, Cocciconfig, Compare_c, Str, Sys, Filename, Printf`.
- Relies on mutable global flags such as `Flag_cocci.show_diff`, virtual rule definitions, temporary-file helpers, and compare utilities supplied by sibling modules.
- Touches stdout redirection through `Unix`, so behavioral correctness depends on disciplined flushing and restoration around Python/OCaml mixed output.

## Integration Points
- This is the central bridge between filesystem fixtures in `sources/coccinelle/tests/` and the semantic engine, because it converts basename conventions into engine invocations and comparison steps.
- Its `cpptestall` and `ctestall` pathways integrate with shell-level helpers such as `scripts/cpptests.sh` and CLI options that drive batch regression runs.
- The public functions declared in `testing.mli` make this module callable from other OCaml front ends without reimplementing fixture discovery or scoring.

## Risks
- The code manages substantial mutable global state across tests; the inline comment explicitly notes that parser bugs or uncleared global state can make `--ctestall` fail even when isolated `--test` runs pass.
- Temporary-file movement and stdout descriptor swapping are easy to get wrong; exceptions between redirect setup and teardown would corrupt subsequent test output if not carefully handled.
- Filename-convention coupling means a silently misplaced `.res`, `.stdout`, or versioned fixture can cause confusing false failures or missing coverage.

## Test/Build Signals
- The module names and comments explicitly reference `tests/`, `tests-big/`, `.res`, `.ok`, `.failed`, `.var`, and compare-with-expected behavior.
- It prints regression summaries and exit codes, so it is directly involved in CI/build pass-fail signaling rather than being a passive library module.
