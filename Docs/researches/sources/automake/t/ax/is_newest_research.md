# Research: sources/automake/t/ax/is_newest

## Purpose
Timestamp-order assertion helper. It checks that no file in a candidate set is newer than a reference file, which is useful for generated-file dependency tests.

## Important APIs/Data Structures
- Key data are the reference `file`, the remaining candidate paths, and the `newer_files` list produced by `find -newer`. There are no local functions.

## Control Flow
The script validates it has at least two arguments, assigns the first as the baseline file, then uses `find ... -newer` over the remaining arguments. If any candidate is newer, it prints a diagnostic list and exits non-zero.

## Dependencies
- It depends on a Bourne-compatible shell and a `find` implementation that supports `-newer`. Generated-file rebuild tests use it to prove that Automake did or did not refresh a target.

## Integration Points
It complements the many makefile dependency tests in this subset by turning timestamp relationships into a reusable assertion instead of repeating `find` logic inline.

## Risks
Timestamp granularity differences across filesystems can make edge cases flaky, especially if the producer and checker run within the same second. The script resolves ties in favor of the reference file, which callers must understand.

## Test/Build Signals
- The file's opening comments frame the scenario as: it under the terms of the GNU General Public License as published by This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the Usage: is_newest FILE FILES.
- Exit `0` means the baseline is at least as new as all compared files, `1` means one or more newer files were found, and `2` is invalid usage.
