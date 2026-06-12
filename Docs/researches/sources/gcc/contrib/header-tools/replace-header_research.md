# Research: sources/gcc/contrib/header-tools/replace-header

## Purpose
This utility rewrites one header include into one or more replacement headers across a set of files.

## Important APIs/data structures
It accepts `-f<header>` for the include to replace and repeated `-r<header>` options for replacement headers. The actual replacement logic is delegated to `headerutils.find_replace_include`, which preserves order, suppresses duplicates, and can also model deletion when the original header is absent from the replacement list.

## Control flow
The script parses options, validates that a `find` header was supplied, prints a summary line, then processes each named file. For each file it reads all lines, asks `find_replace_include` for a rewritten source buffer, and if a nonempty rewritten buffer is returned, overwrites the file and prints `<file>: Changed`; otherwise it prints the filename unchanged.

## Dependencies
Depends on `headerutils.py` and write access to target files.

## Integration points
Useful as a lower-level transformation primitive alongside the more inference-heavy `gcc-order-headers` and `reduce-headers`.

## Risks
It only rewrites quoted includes that `headerutils` recognizes. The transformation is purely textual and does not validate that the replacements preserve build correctness.

## Test/build signals
No automatic tests. The immediate signal is which files print `Changed`; downstream correctness must be checked by rebuilding.
