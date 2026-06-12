# Research: sources/autoconf/build-aux/vc-list-files

## Purpose

`vc-list-files` prints the version-controlled files in the current source tree, abstracting over several VCS backends. It is a generic maintainer helper for file enumeration.

## Important APIs/Data Structures

The main control variables are `scriptversion`, `postprocess`, and the positional directory list. There are no complex data structures; the key logic is the VCS dispatch table that selects `git`, `hg`, `bzr`, `CVS`, or `svn` enumeration commands.

## Control Flow

The script handles `--help`, `--version`, and `-C SRCDIR`, optionally prefixing reported paths when `-C` changes directories. If no directory arguments are given, it defaults to `.`. For each requested directory it detects the VCS type by testing for `.git`, `.hg`, `.bzr`, `CVS`, or `.svn`. It then executes the backend-specific listing command: `git ls-tree -r HEAD`, `hg locate`, `bzr ls -R --versioned`, CVS helper logic using `cvsu` or a fallback `awk` scan of `CVS/Entries`, or `svn list -R`. Path post-processing is done through shell-evaluated `sed` prefixes to keep results relative to the original source root.

## Dependencies

It depends on the appropriate VCS client for the detected checkout type, plus `sed`, `awk`, and `find` in some branches. The Git path assumes a valid `HEAD` tree and ignores git symlinks intentionally.

## Integration Points

This helper is part of the gnulib maintenance toolkit and may be used by generic maintainer checks that need a source-file list without assuming one VCS. In this repository it is refreshed by `fetch.pl` along with other shared `build-aux` utilities.

## Risks

The script uses `eval` to splice together command lines with `postprocess`, so quoting assumptions matter. The Git branch only sees `HEAD`, not uncommitted files, which is correct for version-controlled enumeration but may surprise users expecting working-tree additions. Some backends such as CVS rely on optional helper tools and otherwise drop to less robust fallback parsing.

## Test/Build Signals

A correct run emits one path per tracked file and exits 0. The main failure signal is the explicit “Failed to determine type of version control used” error. Backend-specific health can also be inferred by whether `-C` preserves prefixes correctly and whether ignored Git symlinks stay excluded.
