# Research: sources/gcc/contrib/make-obstacks-texi.pl

## Purpose
Extracts the Obstacks section from glibc's `memory.texi` and rewrites cross-references so GCC can refresh `libiberty/obstacks.texi` from the upstream manual.

## Important APIs/Data Structures
The script treats the whole input as one string in `$data`, uses regex slicing to isolate the `@node Obstacks` section, and rewrites `@xref`/`@pxref` targets. `@nodes` is used to exempt references that point to nodes retained inside the extracted section.

## Control Flow
It validates a single argument, reads the entire Texinfo file, trims everything before the Obstacks node and after the next node boundary, rewrites references to point at the glibc manual, then walks local nodes to undo rewritten references that should remain internal. The final transformed text is printed to stdout.

## Dependencies
Requires Perl with `strict` and `File::Basename`. It does not shell out, but it assumes glibc's `memory.texi` keeps the expected node names and layout.

## Integration Points
This is a content-sync helper between glibc documentation and GCC/libiberty documentation. Typical use is redirecting stdout into `libiberty/obstacks.texi`.

## Risks
The extraction is purely regex-based, so upstream format drift in `memory.texi` can silently produce truncated or malformed output. It also assumes the Obstacks section is contiguous and delimited by the next `@node`.

## Test/Build Signals
No direct tests are present. The primary signal is deterministic text transformation with immediate output, so failures usually surface when regenerated Texinfo is reviewed or built.
