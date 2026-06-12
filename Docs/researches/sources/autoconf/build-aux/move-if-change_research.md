# Research: sources/autoconf/build-aux/move-if-change

## Purpose

`move-if-change` replaces a destination file only when new content differs, otherwise it deletes the temporary source. It is a small optimization helper used in generated-file workflows to avoid needless timestamp churn.

## Important APIs/Data Structures

The script exposes a tiny CLI API: either `SOURCE DEST`, `--help`, or `--version`. The only meaningful configurable variable is `CMPPROG`, which defaults to `cmp`. Internal state is minimal: `cmpprog`, `usage`, `help`, and `version`.

## Control Flow

The script first parses help and version options, rejects invalid flags, and requires exactly two positional arguments. If the destination exists and `cmp` reports that source and destination have identical contents, it removes the source and leaves the destination untouched. Otherwise it tries `mv -f` from source to destination. If that move fails, it performs a concurrent-update tolerance check: if the destination now exists and matches the source, it deletes the source instead of reporting failure.

## Dependencies

It depends only on a Bourne-compatible shell, `cmp` or an alternative named through `CMPPROG`, `mv`, and `rm`. Its simplicity is deliberate so it can be used in many bootstrapping and generated-file contexts.

## Integration Points

This is one of the generic helper scripts imported via `fetch.pl` from gnulib. It typically fits into make rules that generate temporary outputs and want stable timestamps on unchanged files, though this repository subset does not show its specific callers.

## Risks

The script assumes that content equality is the only criterion for skipping replacement; metadata changes are ignored. It also assumes POSIX-like rename semantics when `mv -f` succeeds. The concurrent-move fallback is intentionally narrow and could still lose race conditions on unusual filesystems or nonstandard tool behavior.

## Test/Build Signals

Expected signals are that identical outputs do not rewrite the destination and that changed outputs do. Error conditions are limited to invalid arguments or underlying `cmp`/`mv`/`rm` failures. A useful build signal is stable timestamps for generated files when content has not changed.
