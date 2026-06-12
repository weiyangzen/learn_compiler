# Research: sources/flex/tools/git2cl

## Purpose
This Perl utility converts `git log` output into GNU-style ChangeLog entries. It can operate as a filter over stdin or invoke `git log` itself, then groups commits by author/date, extracts changed files, and wraps commit messages into a formatted ChangeLog layout.

## Important APIs/Data Structures
Important functions are `key_ready()`, `strptime()`, `mywrap()`, `last_line_len()`, and `wrap_log_entry()`. Core state is carried in `@date`, `$author`, `@files`, `$comment`, `$state`, and `$done`, with a three-state parser for header, comment, and file sections of `git log --pretty --numstat --summary`.

## Control Flow
Startup decides between stdin and a spawned `git log` command. The main loop reads one line at a time, parsing author and date headers in state `0`, comment text in state `1`, and file paths in state `2`. When a record completes, it prints a dated ChangeLog entry, wraps the file list and message text, resets state, and continues; a final flush handles trailing buffered data after EOF.

## Dependencies
It depends on Perl modules `POSIX`, `Text::Wrap`, and `FileHandle`, on `git log` output in the expected `LC_ALL=C` format, and on GNU-style ChangeLog conventions. Its date parser assumes English month abbreviations and the specific `git log` date layout.

## Integration Points
The script is a developer tool rather than part of the normal build. It integrates with repository history workflows and release engineering that still produce ChangeLog-style summaries from Git metadata.

## Risks
The parser is format-sensitive: changes to `git log` output, locale, or commit formatting can break extraction. Merge commits are intentionally skipped in one path, which is pragmatic but means some history is omitted from generated output.

## Test/Build Signals
Success is practical rather than compiled: the script should emit well-wrapped ChangeLog entries with correct dates, authors, file lists, and messages. Failures usually appear as parse errors, malformed wrapping, or missing entries.
