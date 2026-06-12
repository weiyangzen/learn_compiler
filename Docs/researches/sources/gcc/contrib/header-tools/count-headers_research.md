# Research: sources/gcc/contrib/header-tools/count-headers

## Purpose
This small analysis script counts how many source files in a supplied list include each `.h` file at least once, helping identify high-fanout headers.

## Important APIs/data structures
It relies on `headerutils.readwholefile` and `headerutils.find_pound_include`. The main data structures are `incl`, a dictionary mapping header names to occurrence counts, and a per-file `dup` dictionary that suppresses repeated includes of the same header within one source file.

## Control flow
The script treats `-h` as help; otherwise each argument is a source file. For every file it reads all lines, extracts local `#include "..."` directives, filters to names ending in `.h`, counts each header at most once per file, sorts the results descending by count, and prints `<count> : <header>`.

## Dependencies
Depends on Python 3 and `headerutils.py`. It does not inspect system includes or build output.

## Integration points
Useful as a quick summary tool before running heavier header normalization or reduction scripts in the same directory.

## Risks
It only sees quoted includes and ignores angle-bracket includes. Counts are file-level presence counts, not total include-line counts, which matters when interpreting results.

## Test/build signals
No tests. The output ordering itself is the signal: a sorted frequency report across the provided file set.
