# Research: sources/gcc/gcc/m2/tools-src/tidydates.py

## Purpose
Reformats copyright date lists inside source-file headers and reports files that appear to lack a copyright notice.

## Important APIs/data structures
- Recursive walker `visit_dir`.
- Date helpers `is_year` and `handle_copyright`.
- File handlers `handle_header`, `bash_tidy`, `c_tidy`, `m2_tidy`.
- `main` dispatches by extension for `.in`, `.py`, `.c`, `.h`, `.def`, and `.mod`.

## Control flow
- `main` recursively scans the current directory tree by extension.
- For each file with more than 20 lines, `handle_header` copies lines to a temporary file until it finds `Copyright (C)`.
- `handle_copyright` rewrites the date list, deduplicates repeated years, inserts line breaks when a maximum width is exceeded, and then the temporary file replaces the original.
- If no copyright line is found, the tool prints a diagnostic.

## Dependencies
- Uses `os`, `pathlib`, `shutil`, and `sys`.
- Depends on comment-leader conventions passed in from the extension-specific wrappers.

## Integration points
- Narrower maintainer utility than `boilerplate.py`; useful when only date formatting needs cleanup.
- Intended for tree-wide hygiene runs rather than build-time execution.

## Risks
- Rewrites files in place via a fixed temporary filename `tmptidy`, which is simple but not concurrency-safe.
- `visit_dir` uses `PurePath.is_file(full)` and `is_dir(full)` in a non-idiomatic way; behavior relies on the underlying `pathlib` API tolerating the extra argument form.
- Only files longer than 20 lines are checked, so short files are ignored.

## Test/build signals
- The visible signal is file diffs after a run plus stderr/stdout diagnostics for missing notices.
- There are no automated regression tests in the file.
