# Research: sources/gcc/contrib/check_GNU_style.sh

## Purpose
Legacy shell implementation of GNU coding-style patch checks. It scans unified diffs for common formatting problems such as long lines, tabs vs spaces misuse, sentence-spacing issues, spacing around punctuation, brace placement, and trailing operators.

## Important APIs/data structures
- Shell helpers: `usage`, `remove_testsuite`, `cat_with_prefix`, `g`, `ag`, `vg`, `col`.
- Temp files: `check_GNU_style.inp`, `check_GNU_style.tmp`, `.2.tmp`, `.3.tmp`, optional `check_GNU_style.stdin`.
- Environment variable `color` defaults to `--color=always`.

## Control flow
The script validates input files or stdin, stores stdin into a temp file when needed, sets traps for cleanup, and determines whether grep output should include filenames. It then extracts added diff lines while filtering out testsuite patches and `+++` headers into a normalized input file.

Specific checks are implemented through grep pipelines: `g` for simple matches, `ag` for compound matches, `vg` for inverse-plus-match patterns, and `col` for 80-column checking with tab expansion and highlighted overflow. The script prints grouped human-readable warnings for each detected rule but does not aggregate them into a single machine-readable report.

## Dependencies
- POSIX shell, `awk`, `grep`/`egrep`, `sed`, `expand`, `paste`, and standard coreutils.

## Integration points
- Historical alternative to `check_GNU_style.py`/`check_GNU_style_lib.py`.
- Designed for ad hoc review of patch files and shell-pipeline use.
- Explicitly skips testsuite hunks because GCC tests often contain intentional formatting that would trip style rules.

## Risks
- Regex-based checks are heuristic and can generate false positives, especially for C syntax edge cases.
- Temporary filenames are fixed in the current working directory, so concurrent runs can interfere.
- Unlike the Python library version, it does not have an obvious unit-tested core.

## Test/build signals
- Useful output consists of section headers followed by matching offending lines.
- Cleanup traps and temp-file removal are operational sanity signals.
- Non-empty output sections indicate style violations; absence of output implies no matches were found.
