# Research: sources/gcc/contrib/header-tools/reduce-headers

## Purpose
`reduce-headers` is the most invasive tool in the header-tools suite. It attempts to remove unnecessary `#include` directives from GCC source files while proving safety by rebuilding host and target objects after each candidate removal.

## Important APIs/data structures
Important globals include `target_priority`, `target_dict`, `header_dict`, `search_path`, `no_remove`, `ignore_list`, and `remove_count`. Core functions are `get_header_info`, `all_headers`, `build_target_dict`, `find_targets`, and especially `try_to_remove`. The script depends on `headerutils` include-info tuples plus build helpers like `get_make_output_parallel`.

## Control flow
After option parsing, it locates host and/or target build directories. For each source file, `try_to_remove` parses non-conditional includes, identifies candidate targets that compile the file, confirms the file builds before modification, then iterates includes from bottom to top. Each candidate include is physically removed from the file, host and target builds are run, and macro-provider analysis is used to keep headers that supply needed preprocessor definitions. Successful removals are committed into the working source; failures are logged and reverted. A final host build verifies the reduced file before summary output.

## Dependencies
Depends on a prepared build tree, optional target build trees, `headerutils.py`, `make`, GCC object naming conventions, and write access to source files and log files.

## Integration points
It is the culmination of the header-tool pipeline and produces logs later consumed by `graph-header-logs`. It also benefits from prior normalization by `gcc-order-headers`.

## Risks
This script rewrites source files in place and performs many builds, so it is expensive and potentially disruptive. It relies on heuristic macro analysis, basename normalization, and a curated target-priority list. Any incomplete build coverage can yield false removals.

## Test/build signals
Signals are explicit: host/target rebuild success after each removal, final bootstrap-style rebuild success, `.bak` backups, per-file `.log` diagnostics, `reduce-headers.sum`, and aggregate removal counts.
