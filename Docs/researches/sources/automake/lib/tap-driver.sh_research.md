# Research: sources/automake/lib/tap-driver.sh

## Purpose
`tap-driver.sh` is Automake's TAP-aware testsuite driver. It runs a test command, parses TAP output, records machine-readable metadata, and prints a colorized summary consistent with Automake's parallel-tests framework.

## Important APIs/Data Structures
- Shell helpers `fatal`, `usage_error`, `print_usage`, and `prefix_lines` support validation and log formatting.
- Runtime state includes `test_name`, `log_file`, `trs_file`, `expect_failure`, `color_tests`, `merge`, `ignore_exit`, `comments`, and similar driver flags.
- The core parser is an embedded Perl program that tracks TAP plan state, test counts, bailout status, TODO/SKIP directives, and aggregate outcomes.
- Output artifacts are the `.log` file containing prefixed TAP transcript plus the `.trs` metadata file containing result fields such as `:test-result:` and recheck/copy directives.

## Control Flow
- The shell front end parses mandatory options, chooses color codes, and runs the test command while redirecting output to the log.
- It then invokes the embedded Perl parser over the recorded TAP stream to classify the run as PASS, FAIL, XFAIL, XPASS, SKIP, or ERROR.
- The Perl loop processes TAP lines, comments, plans, diagnostics, and bailout semantics, and it synthesizes Automake result metadata.
- Finally the driver appends result lines to the log, prints the console summary, and writes the `.trs` file for higher-level harness aggregation.

## Dependencies
- Requires `perl` for the TAP parser and shell tools such as `sed` and `awk`-style text processing conventions.
- It participates in Automake's parallel test harness alongside `test-driver` and make-fragment rules under `lib/am/check*.am` outside the listed subset.
- Distributed as an executable helper via `lib/local.mk`.

## Integration Points
- Generated make rules for TAP tests point at this script and rely on its `.trs` schema.
- The color-code comment explicitly says it must stay in sync with `lib/am/check.am`, indicating a tight contract with Automake's makefile templates.
- Installed with other auxiliary helpers so downstream packages can run TAP tests without bundling their own parser.

## Risks
- It has two-language complexity: shell setup plus embedded Perl TAP parsing.
- TAP is flexible, so edge cases like missing plans, late plans, diagnostics, and bailout handling are easy places for regressions.
- Metadata schema changes would ripple into the rest of Automake's test harness.

## Test/Build Signals
- Correct behavior is visible in `.log` and `.trs` outputs and in colorized console summaries matching TAP input.
- The script exposes `--help` and `--version` for smoke testing, and a nonzero parse/runtime status propagates to the harness.
- `lib/local.mk` ensures the helper ships executable with Automake.
