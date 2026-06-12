# Research: sources/ccache/unittest/test_hashutil.cpp

## Purpose
This file tests higher-level hashing helpers that derive digests from command output and source-text scanning for temporal macros.

## Important APIs/data structures
- `hash_command_output` and `hash_multicommand_output`.
- `check_for_temporal_macros` returning `HashSourceCodeResult` flags like `found_time`, `found_date`, and `found_timestamp`.
- `Hash` digests used as comparison targets.
- Local helper `hco(...)` for script/batch-file setup.

## Control flow
The command-output tests create tiny shell or batch scripts, then compare resulting digests across whitespace normalization, `%compiler%` substitution, stdout/stderr equivalence, multi-command concatenation, and error handling. The temporal-macro test is the dense part: it scans many string slices to ensure `__TIME__`, `__DATE__`, and `__TIMESTAMP__` are detected only as standalone macros, including boundary conditions near AVX-sized scanning windows.

## Dependencies
Direct dependencies are `ccache/hash.hpp`, `ccache/hashutil.hpp`, `ccache/util/file.hpp`, `ccache/util/format.hpp`, doctest, POSIX `chmod`/`stat` support, and `testutil.hpp`.

## Integration points
These helpers influence compiler identity hashing and source hashing policy, especially around temporal macros that can invalidate direct-mode safety or cache reuse.

## Risks
The suite depends on local process execution and platform-specific scripting differences. The temporal-macro expectations are exact and performance-oriented, so implementation changes in scanning strategy or command normalization may require coordinated updates.

## Test/build signals
`hashutil` is an important regression signal for command-derived hash stability and temporal-macro detection, both of which directly affect cache correctness.
