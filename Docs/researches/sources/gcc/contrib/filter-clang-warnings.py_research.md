# Research: sources/gcc/contrib/filter-clang-warnings.py

## Purpose
`filter-clang-warnings.py` post-processes a clang build log, removing warnings that GCC maintainers currently consider known or uninteresting so the remaining warnings are easier to triage.

## Important APIs/Data Structures
The core data structure is the `ignores` dictionary in `skip_warning()`, mapping path substrings to warning-message substrings that should be suppressed. The main loop builds a de-duplicated `messages` set of retained warning lines and prints them in sorted order followed by a total count.

## Control Flow
The script parses one positional `log` argument, reads all lines, and searches each stripped line for `': warning: '`. It discards libffi and `Makefile` locations immediately, then consults `skip_warning()` to drop known benign warnings based on path/message substring matches. Surviving lines are added to a set and printed after sorting.

## Dependencies
It uses only the Python standard library `argparse`. All policy knowledge is embedded directly in the source file.

## Integration Points
This fits into compiler-maintenance workflows where GCC is built with clang and the resulting warning log needs triage. The ignore list captures subsystem-specific warning debt and can be updated as code is cleaned up.

## Risks
The suppression policy is substring-based and therefore approximate; a broad key like `''` affects all files, and overly generic message fragments can hide unrelated warnings. The ignore database is hand-maintained and can become stale as clang warning texts evolve.

## Test/Build Signals
There is no unit test module. The script's output count and the sorted retained warning list are the main runtime signals for whether a clang build introduced new actionable warnings.
