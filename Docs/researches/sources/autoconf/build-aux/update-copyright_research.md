# Research: sources/autoconf/build-aux/update-copyright

## Purpose

`update-copyright` scans files in-place and updates the first recognized copyright notice for a target holder so that its trailing year includes the current year, optionally normalizing formatting and interval usage.

## Important APIs/Data Structures

The script is built around regex configuration rather than many named functions. Core data includes `$copyright_re`, `$circle_c_re`, `$ndash_re`, `$holder`, `$prefix_max`, `$margin`, `$tab_width`, `$this_year`, and `$eol`. Environment variables `UPDATE_COPYRIGHT_FORCE`, `UPDATE_COPYRIGHT_USE_INTERVALS`, `UPDATE_COPYRIGHT_YEAR`, `UPDATE_COPYRIGHT_MAX_LINE_LENGTH`, and `UPDATE_COPYRIGHT_HOLDER` control behavior. The main implicit data structure is the matched copyright statement plus its detected line prefix.

## Control Flow

The shell/perl prologue invokes Perl in in-place editing mode over each input file. Perl initialization derives formatting parameters, picks the current year, and decides whether line endings should remain CRLF or normalize to LF. It then scans the whole file for the first copyright statement that matches a tightly constrained pattern: `Copyright`, an optional `(C)`-style marker, a year list, and the configured holder name, all with a consistent prefix. When it finds a matching statement, it updates the final year if needed, optionally forces reformatting, normalizes whitespace, optionally expands or collapses year intervals, wraps the result to the configured margin while preserving prefixes, and replaces the original statement in-place. If nothing is recognized, it emits a warning naming the file.

## Dependencies

The script depends on Perl with `re 'eval'`, UTF-8 source support, and in-place editing. It also depends on a very specific set of copyright-layout conventions so the regex recognizer can find a statement reliably.

## Integration Points

In this repository it is part of the imported maintainer helper set and is wrapped by `cfg.mk` via `update-copyright-env` and the `update-release-year` target. That pairing updates `configure.ac`’s `RELEASE_YEAR` and then lets generic maintainer rules normalize file copyright lines consistently.

## Risks

The recognizer is intentionally conservative, so valid-looking copyrights can be skipped if prefixes are inconsistent or formatting drifts outside the expected pattern. Because the script edits in place, a bad regex change could rewrite many files incorrectly. The interval-rewriting logic is also policy-laden: different settings either expand ranges, collapse consecutive runs, or compress everything to a minimal containing range.

## Test/Build Signals

Warnings for “copyright statement not found” are the main negative signal. Positive signals are correctly updated year lists, preserved comment prefixes, and wrapped lines within the configured margin. Since `cfg.mk` exposes environment presets, running the maintainer copyright target is the practical build-time integration test for this script.
