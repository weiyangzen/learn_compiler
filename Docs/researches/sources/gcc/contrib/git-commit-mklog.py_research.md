# Research: sources/gcc/contrib/git-commit-mklog.py

## Purpose
This wrapper extends `git commit` so GCC’s mklog-based commit-message generation can be driven through environment variables while still accepting ordinary `git commit` flags.

## Important APIs/data structures
It parses wrapper-specific options `-b/--pr-numbers`, `-p/--fill-up-bug-titles`, and `--co`. It builds `mklog_args`, serializes them into the `GCC_MKLOG_ARGS` environment variable as JSON, and sets `GCC_FORCE_MKLOG=1`. `unknown_args` holds all remaining commit arguments.

## Control flow
The script copies the current environment, parses known wrapper flags while leaving unknown flags untouched, converts PR options into `mklog_args`, optionally adds `Co-Authored-By` trailers by appending quoted `--trailer` strings into `unknown_args`, joins the remaining arguments into a `git commit ...` shell command, and executes it with the modified environment.

## Dependencies
Depends on Python 3, `git`, and whatever hook or commit logic consumes `GCC_FORCE_MKLOG` and `GCC_MKLOG_ARGS`, likely `prepare-commit-msg` plus `mklog.py`.

## Integration points
Installed as the `gcc-commit-mklog` alias by `gcc-git-customization.sh`. It bridges user CLI flags into GCC’s commit-template machinery without changing git itself.

## Risks
Argument handling is string-based and ends with `shell=True`, so quoting can be fragile, especially for `--co` values or pre-quoted git options. The script delegates all real validation to downstream git and mklog consumers.

## Test/build signals
No internal tests. Success is a normal `git commit` run whose environment causes GCC mklog generation and optional PR/co-author enrichment to appear in the final commit message.
