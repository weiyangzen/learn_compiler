# Research: sources/gcc/contrib/relpath.sh

## Purpose
Prints the relative path from one directory to another, with limited canonicalization support for `..` components.

## Important APIs/Data Structures
Defines helper functions `parent()` and `canonicalize()` to normalize paths without requiring both endpoints to exist. Main variables are `from`, `to`, and `back`, where `back` accumulates needed `../` segments.

## Control Flow
The script validates `FROM` and `TO`, strips trailing slashes, optionally canonicalizes either path when `..` appears, then repeatedly shortens `from` until it is a prefix of `to`, counting how many `../` hops are needed. It finally prints either `back/to`, just one side, or `.` when the paths are identical.

## Dependencies
Pure POSIX shell plus `basename`, `dirname`, `pwd`, and filesystem existence checks. Canonicalization requires some ancestor directory in the chain to exist.

## Integration Points
Useful as a tiny utility in build or documentation scripts that need stable relative paths without relying on GNU `realpath --relative-to`.

## Risks
Canonicalization is partial and can fail when neither path can be resolved past `..`. It assumes simple prefix semantics on shell strings, so unusual path forms or symlink-sensitive cases are not handled like a full path library would.

## Test/Build Signals
No tests are included. The usage path and explicit error messages for bad arguments, unresolved `..`, and missing common ancestors are the main built-in checks.
