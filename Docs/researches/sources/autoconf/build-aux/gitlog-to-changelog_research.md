# Research: sources/autoconf/build-aux/gitlog-to-changelog

## Purpose

`gitlog-to-changelog` converts Git history into GNU ChangeLog-style text. In the Autoconf tree it is used by distribution logic in `Makefile.am` to generate `ChangeLog` content from Git commits instead of maintaining the file manually.

## Important APIs/Data Structures

Important helpers include `usage`, `print_version`, `shell_quote`, `quoted_cmd`, `parse_amend_file`, and `git_dir_option`. The main option-backed state includes `since_date`, `until_date`, `format_string`, `amend_file`, `append_dot`, `cluster`, `ignore_matching`, `ignore_line`, `strip_tab`, `strip_cherry_pick`, `commit_timezone`, and `srcdir`. `parse_amend_file` builds a hash mapping 40-character SHA1s to Perl code that post-processes individual log entries.

## Control Flow

The script parses options, converts `--since` and `--until` into `git log` arguments, parses any amend file into a per-commit transformation map, and constructs a `git log --log-size --pretty=format:...` command. It then streams each log record by first reading its reported byte size, extracting the leading SHA, and optionally applying “Safe” Perl amendments to the commit body. Additional cleanup stages can strip cherry-pick metadata, ignore matching commits or lines, and detect “skipped” commits from gitmerge-style merge messages. For each retained commit, it derives the date line, detects “tiny change” annotations, formats co-authors into ChangeLog headers, decides whether to cluster under the previous header, optionally appends punctuation to the first summary line, optionally strips an extra leading tab, and emits the final tab-indented ChangeLog entry.

## Dependencies

The script depends on Perl modules `Getopt::Long`, `POSIX`, and `Safe`, along with Git commands. It assumes a Git version new enough to support `--log-size` and the chosen pretty-format directives. If `--srcdir` is used, it depends on `git rev-parse --show-toplevel` to derive the right `.git` directory.

## Integration Points

`Makefile.am` uses this script in the `gen-ChangeLog` target, feeding it a configured start date. The output becomes the distributed `ChangeLog`. The optional amend-file mechanism also provides an integration point for packaging or release processes that need post-hoc attribution or wording corrections without rewriting Git history.

## Risks

The script interprets commit metadata by convention, so malformed `Co-authored-by`, cherry-pick trailers, or unusual message formatting can lead to imperfect ChangeLog output. The amend feature executes supplied Perl code in a `Safe` compartment, which is safer than raw `eval` but still adds complexity. It also relies on the exact `git log --log-size` framing format; incompatible Git versions are fatal.

## Test/Build Signals

A healthy run emits formatted ChangeLog text and exits 0. Strong signals include warnings for empty commit messages, skipped commits, duplicate or malformed amend-file SHA blocks, and unexpected Git exit codes. In the Autoconf build, successful `gen-ChangeLog` generation during `make dist` is the practical integration test.
