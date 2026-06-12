# Research: sources/gcc/contrib/header-tools/show-headers

## Purpose
`show-headers` prints a tree-like view of the headers transitively included by a source file, highlighting repeated inclusions and optionally emphasizing named headers of interest.

## Important APIs/data structures
Global state includes `seen`, `output`, `summary`, `highlight`, and `incl_dirs`. Main helpers are `append_1`, `find_include_data`, and `process_include`. It relies on `headerutils.find_unique_include_list`, `find_pound_include`, and `find_gcc_bld_dir`.

## Control flow
The script parses one source file plus optional `-i<dir>` search-path additions and `-s<header>` highlight targets. It discovers a build directory if possible, prepends source and build directories to its header search path, reads the source file’s direct includes, and recursively processes each included header. First occurrences are printed plainly, the second occurrence gets a `(1)` marker retroactively added to the original line, and later duplicates are annotated with occurrence counts. Highlighted headers receive an arrow suffix and a summary at the end.

## Dependencies
Depends on `headerutils.py`, a GCC source tree, and optionally a nearby build directory containing generated headers.

## Integration points
This is a read-only exploration tool that helps explain include nesting before attempting header reduction or reordering.

## Risks
Search-path order affects the interpreted include tree. It is basename-oriented in output and does not reason about conditional compilation or macro dependencies, so the displayed hierarchy is informative rather than authoritative.

## Test/build signals
No tests. Success is a printed include tree and, when requested, a highlight summary stating whether specific headers are included.
