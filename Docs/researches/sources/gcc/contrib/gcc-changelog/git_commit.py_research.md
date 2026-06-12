# Research: sources/gcc/contrib/gcc-changelog/git_commit.py

## Purpose
`git_commit.py` is the core parser and validator for GCC's git-based ChangeLog workflow. It interprets commit metadata and message bodies, validates GCC-specific ChangeLog conventions, deduces missing ChangeLog locations, auto-adds entries for new files in eligible subtrees, and can render final ChangeLog text.

## Important APIs/Data Structures
Top-level policy tables include `default_changelog_locations`, `bug_components`, `ignored_prefixes`, `wildcard_prefixes`, and `misc_files`. `Error` represents validation failures, `ChangeLogEntry` stores one logical ChangeLog section with authors, PRs, files, wildcard patterns, lines, and a parentheses stack, `GitInfo` holds parsed commit metadata, and `GitCommit` orchestrates parsing and validation. Utility regexes cover author lines, PR syntax, ChangeLog location headers, star-prefixed items, revert/cherry-pick annotations, and formatting constraints.

## Control Flow
`GitCommit.__init__` initializes policy, skips copyright-year-only commits, validates commit-message structure, optionally switches context for revert commits, checks author email encoding, extracts PRs from the subject, and rejects mixed normal-code plus ChangeLog/DATESTAMP commits. It then locates the ChangeLog portion of the message, parses entries line by line, extracts file names and patterns, checks empty descriptions and broken parentheses, deduces missing ChangeLog folders, validates wildcard usage, ensures mentioned files match actual modified files, auto-adds new-file entries when allowed, checks location correctness, and records any remaining subject PRs as errors. `to_changelog_entries()` renders validated entries back into dated ChangeLog text, handling cherry-picks, reverts, co-authors, and top-level PR inheritance.

## Dependencies
The module uses standard-library modules `difflib`, `os`, `re`, `sys`, and `collections.defaultdict`. It is the foundational dependency for `git_repository.py`, `git_email.py`, `git_check_commit.py`, `git_update_version.py`, and the test suite.

## Integration Points
This file is the semantic engine of the `gcc-changelog` tooling. It supports both live git commits via `GitInfo` from repositories and patch-email parsing via `GitEmail`, providing a shared policy implementation for local validation, patch review, and automated ChangeLog generation.

## Risks
The module encodes a large amount of project-specific policy directly in regexes and hard-coded tables, so policy drift in GCC procedures requires careful synchronized updates. Parsing is line-based and can misbehave on unusual formatting, although many such cases are explicitly covered. Auto-adding new files is convenient but introduces subtle behavior that must stay aligned with maintainer expectations.

## Test/Build Signals
This module has strong indirect test coverage via `test_email.py`, which exercises many edge cases. Runtime signals include rich `Error` objects with optional diff details, `warnings` for auto-added files and missing cherry-pick metadata, and deterministic rendered ChangeLog output from `to_changelog_entries()`.
