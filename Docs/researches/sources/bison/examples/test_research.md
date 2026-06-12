# Research: sources/bison/examples/test

## Purpose
This shell script is the shared test harness for example programs. Its purpose is to normalize how example tests locate built binaries or Java classes, run them with stdin fixtures, compare stdout/stderr, and report PASS/FAIL/SKIP in an Automake-friendly way.

## Important APIs/Data Structures
Key interfaces are the derived variables `me`, `medir`, `cwd`, and `strip_prompt`; the `prog`, `cleanup`, `skip`, and `run` shell functions; the prompt-stripping and diff-option normalization logic; and the convention that a per-example `.test` script is sourced at the end. `run` is the main API consumed by individual test files.

## Control Flow
At startup the harness determines whether the exercised artifact is a native program or a Java class, creates an isolated temporary directory, and installs cleanup traps. Each `run` call writes expected output, executes `prog` with the current `input` file, merges stdout and stderr according to flags, normalizes dynamic trace lines, diffs expected versus actual output, and updates the global status.

## Dependencies
It depends on `/bin/sh`, `diff`, `sed`, `expr`, the build-tree layout for examples and Java helper scripts, and environment behavior such as `uname` on Cygwin for Java classpath translation. Individual example tests depend on this harness for all execution and comparison logic.

## Integration Points
This file integrates with `sources/bison/examples/local.mk` through `TEST_LOG_COMPILER` and with every example `.test` script in the tree. It is the common abstraction that lets example tests stay focused on inputs and expected outputs instead of process management.

## Risks
Because it normalizes stderr, prompts, JVM noise, and temporary directories, it is easy to introduce a change that masks real failures or creates false diffs. The native-vs-Java dispatch logic is also a critical compatibility point across platforms.

## Test/Build Signals
Signals include `PASS`, `FAIL`, and `SKIP` lines, temporary per-test working directories, support for `-n`, `-noerr`, and `-t` flags in `run`, and explicit diff normalization for parser trace lines and Java `_JAVA_OPTIONS` noise.
