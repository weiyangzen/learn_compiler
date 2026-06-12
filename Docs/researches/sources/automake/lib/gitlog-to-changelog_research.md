# Research: sources/automake/lib/gitlog-to-changelog

## Purpose
`gitlog-to-changelog` converts `git log` output into GNU-style ChangeLog entries. It is a Perl program wrapped in a POSIX-shell prologue so projects can regenerate textual change histories from repository metadata.

## Important APIs/Data Structures
- Perl subroutines include `usage`, `print_version`, `shell_quote`, `quoted_cmd`, `parse_amend_file`, and `git_dir_option`.
- Global state tracks command-line options such as amend rules, clustering behavior, ignore patterns, strip policies, date bounds, and log format.
- The script uses structured commit metadata assembled from `git log` format output, then rewrites it into ChangeLog headers and bullet items.
- `parse_amend_file` is a notable extension point: it maps commit IDs to Perl substitution code that mutates log text or metadata.

## Control Flow
- A shell/perl polyglot prologue re-execs the file under `perl -wSx`, enabling execution on older POSIX systems.
- Option parsing configures the git invocation, output cleanup rules, and metadata transforms.
- The script runs `git log`, parses commit boundaries and special trailer syntax, clusters adjacent entries when allowed, and emits formatted ChangeLog text.
- An `END` block explicitly checks stdout close errors so pipeline failures still surface.

## Dependencies
- Requires Perl modules `Getopt::Long` and `POSIX`.
- Invokes `git log` externally and may inspect repository layout through `--srcdir` and `git_dir_option`.
- Uses regex-heavy parsing and assumes the git log format string matches the script's expectations.

## Integration Points
- Distributed as an Automake auxiliary script via `lib/local.mk`.
- Intended for maintainer workflows, release engineering, and generated ChangeLog artifacts rather than standard package builds.
- Supports source-tree-specific amend files so projects can curate generated history without editing the tool.

## Risks
- Parsing is tightly coupled to git log formatting; local modifications to the format string or unexpected commit text can affect clustering or trailer stripping.
- Allowing amend files to inject Perl substitutions is powerful but unsafe if the file contents are untrusted.
- Date/timezone handling and trailer heuristics can subtly change emitted ChangeLog grouping semantics.

## Test/Build Signals
- Success is observable when `git log` input yields grouped ChangeLog entries with correct dates, authors, and subjects.
- The script exposes `--help` and `--version`, and its `END` block treats output-close failures as build-significant errors.
- There are no direct build hooks in the listed subset beyond distribution through `lib/local.mk`.
