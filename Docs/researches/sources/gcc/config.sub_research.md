# Research: sources/gcc/config.sub

## Purpose
`config.sub` validates and canonicalizes user-supplied configuration aliases into standard GNU tuples like `cpu-vendor-os` or `cpu-vendor-kernel-os`.

## Important APIs/data structures
Important shell variables are `timestamp`, `me`, `usage`, `version`, `help`, `field1..field4`, `basic_machine`, `basic_os`, `cpu`, `vendor`, `kernel`, and `os`. The file's main data structure is effectively its enormous alias/canonicalization `case` tables.

## Control flow
The script handles `--help`, `--version`, and `--time-stamp`, rejects missing or extra arguments, and allows `*local*` passthrough early. It then splits the input on hyphens, classifies it into one-, two-, three-, or four-component forms, and progressively canonicalizes shorthand CPU names, vendor aliases, kernels, and OS spellings through a long series of `case` rewrites. The end of the script infers a default vendor for some remaining patterns and prints the final canonical tuple.

## Dependencies
Dependencies are minimal: Bourne shell behavior, `sed`, and standard shell builtins.

## Integration points
Autoconf, configure wrappers, and scripts such as `config.guess` rely on `config.sub` to normalize explicit `--build`, `--host`, and `--target` arguments before platform-specific logic runs.

## Risks
Coverage is maintained by hand and spans many obsolete aliases, so drift is a constant risk. An incorrect canonicalization here cascades into wrong configure branches, wrong tool prefixes, or unsupported target selection.

## Test/build signals
Signals include successful canonicalization of common aliases, sensible error messages for malformed tuples, and configure logs showing normalized build/host/target names that match the intended architecture and OS.
