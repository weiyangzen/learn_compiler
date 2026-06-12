# Research: sources/gcc/contrib/reghunt/bin/gcc-cleanup

## Purpose
Removes source, object, and install trees between regression hunts.

## Important APIs/Data Structures
It sources `gcc-svn-env` to discover `REG_SRCDIR`, `REG_BUILDDIR`, and `REG_PREFIX`, then recursively deletes `${REG_SRCDIR}/gcc`, `${REG_BUILDDIR}/obj`, and `${REG_PREFIX}`.

## Control Flow
If the relevant environment variables are not already set, the script searches for a `gcc-svn-env` file in the current directory, parent directory, or `${HOME}/etc`. Once loaded, it runs three `rm -rf` operations.

## Dependencies
Requires shell access to the environment file and permission to delete the configured directories.

## Integration Points
Used by higher-level `reghunt` scripts and `examples/testall` to ensure each hunt starts from a clean source/build/install state.

## Risks
This is intentionally destructive and trusts the sourced environment file completely. A misconfigured path can erase the wrong tree.

## Test/Build Signals
There are no tests and almost no logging. Successful completion simply means the targeted directories no longer exist.
