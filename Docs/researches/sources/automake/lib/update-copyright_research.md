# Research: sources/automake/lib/update-copyright

## Purpose
`update-copyright` rewrites the first recognized copyright statement in each target file so the year list includes the current year and follows a normalized wrapping and interval style.

## Important APIs/Data Structures
- This is a shell/perl polyglot; the shell prologue re-execs the file under Perl with `-0777 -pi`, so each file is slurped whole and edited in place.
- Core regex state includes `$copyright_re`, `$circle_c_re`, `$ndash_re`, `$holder`, `$prefix_max`, and `$margin`.
- Environment variables are a major API surface: `UPDATE_COPYRIGHT_HOLDER`, `UPDATE_COPYRIGHT_FORCE`, `UPDATE_COPYRIGHT_USE_INTERVALS`, `UPDATE_COPYRIGHT_YEAR`, and `UPDATE_COPYRIGHT_MAX_LINE_LENGTH`.
- Main parsed structures are the detected statement prefix, holder regex, final-year capture, and wrapped replacement string.

## Control Flow
- Startup configures the current year, line-ending style, holder string, and formatting parameters.
- A regex scan walks the file contents looking for the first copyright block matching the expected prefix/holder/year-list structure.
- When found, the script updates the final year if needed, optionally expands or contracts year intervals, normalizes whitespace, wraps lines within the target margin, and replaces the original statement in place.
- If no recognizable statement is found, it prints a warning to stderr for that file.

## Dependencies
- Requires Perl with `strict`, `warnings`, and `re 'eval'`.
- Uses in-place file editing through Perl rather than temporary shell files.
- Expects caller-provided files to use recognizable copyright formatting conventions.

## Integration Points
- Distributed as an executable helper by `lib/local.mk`.
- Intended for maintainer workflows, especially automated copyright-update targets in release or housekeeping rules.
- Its environment-variable interface makes it easy for project-specific scripts to tune holder names and interval behavior.

## Risks
- Regex-based in-place edits are powerful but brittle; unusual comment formatting or nonstandard copyright text can be skipped or mis-normalized.
- `re 'eval'` and dynamic regex construction increase complexity and make correctness sensitive to careful quoting.
- Because only the first matching statement is updated, files with multiple relevant notices may need separate handling.

## Test/Build Signals
- A good signal is a file diff showing updated years plus wrapped, normalized formatting with preserved line endings.
- Warning output for unmatched files is intentional and should be treated as a workflow cue rather than a crash.
- Packaging/install integration is via `lib/local.mk`; there are no configure-time hooks in the listed subset.
