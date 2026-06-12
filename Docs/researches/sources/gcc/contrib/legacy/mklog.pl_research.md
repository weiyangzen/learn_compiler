# Research: sources/gcc/contrib/legacy/mklog.pl

## Purpose
Generates a ChangeLog skeleton from a `diff -up` or `diff -cp` patch, optionally prepending it inline to the patch file. It is the legacy Perl implementation of GCC's ChangeLog helper workflow.

## Important APIs/Data Structures
Uses `%cl_entries` to accumulate output per ChangeLog path, `get_clname` to find the nearest `ChangeLog`, `remove_suffixes` to normalize diff paths, and `is_context_hunk_start`/`is_unified_hunk_start`/`is_top_level` to classify hunks and candidate declarations. User identity comes from `~/.mklog` or `git config`.

## Control Flow
Startup loads user metadata, parses `-i/--inline`, and reads the whole diff into memory. The main loop tracks left/right filenames, determines the affected file at each hunk start, scans changed lines for plausible top-level functions or type declarations, and emits grouped ChangeLog entries. Inline mode writes the generated log plus original diff through a temp file and atomic rename.

## Dependencies
Requires Perl plus `File::Temp` and `File::Copy`. Shells out to `date`, `dirname`, `basename`, and `git config`, and expects patch syntax compatible with unified or context diffs.

## Integration Points
Integrates with GCC's distributed `ChangeLog` layout by walking parent directories until it finds a matching file. It can be used in patch-preparation tooling or manually from contributor workflows that still expect ChangeLog stubs.

## Risks
Function-name detection is heuristic and intentionally over-approximates, so templates, macros, or unusual declarations can be mislabeled. It assumes GCC-tree-relative paths and old diff formats, and the script reads the full patch into memory before processing.

## Test/Build Signals
There is no self-test in this file. Reliability signals are mainly the explicit usage text, error paths for malformed diffs or missing identity settings, and the existence of the newer Python rewrite plus `test_mklog.py` elsewhere in the same directory.
