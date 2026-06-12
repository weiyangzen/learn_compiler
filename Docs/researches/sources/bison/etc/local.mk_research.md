# Research: sources/bison/etc/local.mk

## Purpose
This Automake fragment registers miscellaneous `etc/` assets for distribution and ensures the configured `bench.pl` helper is installed into the build tree. Its role is packaging, not parser logic.

## Important APIs/Data Structures
The relevant data structures are Automake variables: `dist_noinst_DATA` for shipping `README.md` and `nodist_noinst_SCRIPTS` for exposing the configured `bench.pl` script. Those variables are the public interface to the surrounding build system.

## Control Flow
When included by the top-level Automake setup, the fragment simply contributes files to distribution and non-installed script lists. There is no internal branching or recipe logic here.

## Dependencies
It depends on Automake's `%D%` directory substitution and on configure-time generation of `bench.pl` from `bench.pl.in`. The build system must already know how `nodist_noinst_SCRIPTS` files are produced.

## Integration Points
Its direct integration points are `sources/bison/etc/bench.pl.in`, which produces the runtime script, and any top-level `local.mk` that aggregates `etc/local.mk`. Distribution archives and in-tree developer tooling both consume the variables defined here.

## Risks
The main risk is omission rather than algorithmic failure: if a file is dropped from these variables, it stops being shipped or generated in the expected place. Because the fragment is tiny, stale path names are more likely than logic bugs.

## Test/Build Signals
The build signal is simple: `bench.pl` should appear as a generated non-installed script and `README.md` should be included in distribution metadata. There are no dedicated tests in this file.
