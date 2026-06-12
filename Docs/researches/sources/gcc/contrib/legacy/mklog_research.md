# Research: sources/gcc/contrib/legacy/mklog

## Purpose
`legacy/mklog` generates a skeleton ChangeLog entry from a patch file or stdin. It is a Python reimplementation of an older Perl tool and targets traditional GCC ChangeLog workflows.

## Important APIs/data structures
Major classes are `RegexCache`, `FileDiff`, and `Hunk`. Important functions include `read_user_info`, `get_parent_changelog`, `find_changed_funs`, `parse_patch`, `get_pr_from_testcase`, and `main`. Parsed diffs are represented as `FileDiff` objects with associated `Hunk` lists; output is grouped by resolved ChangeLog file.

## Control flow
`main` reads author identity from `~/.mklog` or git config, parses CLI flags, reads patch contents, and calls `parse_patch` to split file headers and hunks for both unified and context diffs. It then builds per-ChangeLog messages by detecting file additions/removals, testsuite PR references, and likely touched functions or macros from hunk text. Output is either written to stdout or prepended inline to the patch file through a temp file and atomic move.

## Dependencies
Depends on Python 3, git config for fallback identity, and diff formats compatible with `diff -up`, `diff -cp`, Subversion, or git-generated patches.

## Integration points
This is a legacy predecessor to newer GCC changelog tools. It still integrates with local developer workflows that expect ChangeLog text prepended to patches.

## Risks
Function-name inference is heuristic and intentionally approximate. Parsing is tightly coupled to traditional diff syntax, and the script may misidentify filenames or symbols in unusual patches. Inline mode rewrites files in place.

## Test/build signals
No explicit tests are embedded. Success is the generated ChangeLog skeleton, optionally prepended into the original patch, with verbose mode exposing parse structure for debugging.
