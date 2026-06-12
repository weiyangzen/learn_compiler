# Research: sources/ccache/misc/update-authors

## Purpose
This utility regenerates the author list in `doc/authors.adoc` from Git commit authors and `Co-authored-by:` trailers, excluding a curated set of pseudonymous names.

## Important APIs/Data Structures
- Constant set: `PSEUDONYMOUS`.
- Target path: `AUTHORS_ADOC`.
- Helper function: `git(*args)` using `subprocess.run(..., check=True, text=True)`.

## Control Flow
`main` sets a locale for collation, gathers primary author names from `git log`, extracts co-authors with a regex over commit bodies, subtracts pseudonymous entries, reads the existing AsciiDoc file, and rewrites the bullet list section with locale-sorted author names while preserving surrounding content.

## Dependencies
It depends on Git, the `en_US.utf8` locale being installed, and the current repository history format.

## Integration Points
- Maintains contributor documentation from source-control metadata.
- The copyright headers in other files reference `doc/authors.adoc` as the canonical contributor list.

## Risks
The locale requirement can fail on systems without `en_US.utf8`. The bullet-list rewrite logic assumes a single contiguous `* ` list section in the target file.

## Test/Build Signals
The script’s successful completion and a sensibly updated `doc/authors.adoc` are the signals; there is no dry-run mode or verification step.
