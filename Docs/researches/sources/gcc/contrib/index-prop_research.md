# Research: sources/gcc/contrib/index-prop

## Purpose
`index-prop` is a tiny Perl filter that rewrites old `cvs diff -c` output so `patch` can apply it reliably by propagating the full pathname from an `Index:` line into the following diff headers.

## Important APIs/data structures
The script operates on the implicit Perl line variable `$_` and one saved variable, `$full`, containing the path extracted from `Index: ...`. The core substitution rewrites the next seven header lines from short filenames to `$full`, unless the line references `/dev/null`.

## Control flow
It reads stdin line by line. On a line matching `^Index: (.*)`, it stores the full path, prints the `Index:` line, then reads and rewrites the next seven lines in place before printing them. All other lines pass through unchanged. The `-wi` Perl shebang means it can also edit files in place with backups according to Perl’s `-i` semantics.

## Dependencies
Depends only on Perl and the legacy structure of CVS context diffs.

## Integration points
This is a compatibility filter for patch pipelines involving historical CVS output, not modern git-based workflows.

## Risks
The script assumes exactly seven header lines follow each `Index:` line, which ties it tightly to a specific diff format. It is not suitable for arbitrary unified diffs or malformed input.

## Test/build signals
No tests. Success is a transformed diff whose `***`/`---` header paths now include the same full pathname as the `Index:` line.
