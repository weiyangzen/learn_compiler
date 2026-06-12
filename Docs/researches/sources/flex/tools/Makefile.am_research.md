# Research: sources/flex/tools/Makefile.am

## Purpose
This Automake fragment distributes the `git2cl` helper as part of Flex's tools payload. Its scope is intentionally tiny: it only marks the script for inclusion in release tarballs and similar distribution outputs.

## Important APIs/Data Structures
The only build variable defined here is `EXTRA_DIST`, populated with `git2cl`. In Automake terms, `EXTRA_DIST` is the data structure that extends what gets packaged beyond compiled targets.

## Control Flow
There is no runtime control flow. During Automake processing, the variable is read and folded into generated distribution rules.

## Dependencies
It depends on Automake's `EXTRA_DIST` semantics and on the presence of the `git2cl` script in the same directory.

## Integration Points
This file integrates the standalone Perl utility into the Flex build and release system. Without it, `git2cl` could exist in-tree but be omitted from distributed source bundles.

## Risks
The file is simple, but because it is the only place naming the distribution artifact, removing or renaming `git2cl` without updating `EXTRA_DIST` would break packaging consistency.

## Test/Build Signals
The signal is build-system level: generated distribution archives should contain `tools/git2cl`. There are no runtime tests encoded here.
