# Research: sources/gcc/contrib/compare_tests

## Purpose
`compare_tests` is a POSIX shell utility for comparing two DejaGNU summary files, or two directories of summary files, and reporting regressions and other noteworthy changes. Its default policy is lenient for improvements and missing/extra files, while `-strict` promotes those cases to failures.

## Important APIs/Data Structures
The script is structured around temporary files in `TMPDIR` for normalized summaries, sorted results, duplicate-name reports, directory listings, and merged directory-wide `.sum` aggregates. It normalizes result classes by mapping `XFAIL` and `ERROR` to `FAIL`, and `XPASS` to `PASS`, then prefixes test names with tool and target using `awk`.

## Control Flow
Argument parsing handles `-strict`, help, and the two required operands. If both operands are directories, the script enumerates `*.sum` files, reports extra files on either side, concatenates common summaries, and recursively reinvokes itself on the merged temporary files. File-to-file mode normalizes the summaries, sorts them by test name, detects duplicate result keys, and then computes six comparisons: new failures of previous passes, new passes of previous failures, newly introduced failing tests, newly introduced passing tests, disappeared passing tests, and disappeared failing tests. `exit_status` is updated based on the active strictness policy and final findings.

## Dependencies
It relies on standard Unix tools: `find`, `sed`, `awk`, `cut`, `sort`, `uniq`, `comm`, `cmp`, `diff`, `grep`/`egrep`, `wc`, and `expr`. It also uses `${CONFIG_SHELL-/bin/sh}` for recursive invocation and a shell `trap` for cleanup.

## Integration Points
The script integrates with DejaGNU `.sum` outputs from GCC-style testsuites and can be driven either on individual result files or on directories produced by multi-config test runs. The directory mode makes it suitable for comparing whole testing batches without requiring a separate orchestration layer.

## Risks
The implementation assumes stable formatting for DejaGNU result lines and summary headers. Temporary file naming is PID-based rather than `mktemp`, so concurrent safety is weaker than newer shell helpers. Directory comparison concatenates common files in lexical order, which is workable but loses per-file boundaries. Duplicate test names are treated as a major anomaly and can create noisy output if the producer intentionally repeats names.

## Test/Build Signals
The script encodes its own acceptance criteria through exit codes: `0` for no interesting difference, `1` for file-mode discrepancies, and directory-mode counts for aggregated failures. There is no dedicated automated test file, but the recursive self-call and categorized reports provide built-in behavioral signals when run on real `.sum` data.
