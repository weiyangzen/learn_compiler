# Research: sources/gcc/contrib/header-tools/included-by

## Purpose
`included-by` searches a GCC source subtree or an explicit file list for files that include one or more target headers.

## Important APIs/data structures
It uses `headerutils.find_gcc_files` to enumerate candidate files and `headerutils.find_unique_include_list` to extract their direct includes. Options control whether to scan headers, source files, current directory depth, or an explicit file list. `num_match` expresses the minimum number of requested headers that must be present.

## Control flow
The script parses flags such as `-i`, `-c`/`-s`, `-a`, `-n<k>`, `-1`, `-2`, and `-f<listfile>`. It defaults to scanning both `.h` and `.c/.cc` files. It then collects candidate paths, sorts them, and for each file checks whether any of the requested header names appear in the unique include list. It prints the filename, optionally annotating which includes matched when `-v` is used.

## Dependencies
Depends on `headerutils.py` and a GCC-like source directory structure if automatic scanning is used.

## Integration points
Acts as a query utility inside the header-tool ecosystem, useful before reordering, reduction, or manual audits.

## Risks
It only checks direct textual includes and uses literal string matching, so path variants or indirect inclusion are not considered. Option parsing is ad hoc, for example `-n` expects the numeric threshold to be concatenated to the flag.

## Test/build signals
No tests. Success is the printed set of matching files; empty output means no files met the threshold.
