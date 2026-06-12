# Research: sources/coccinelle/extra/maintainers.ml

## Purpose
This module manages subsystem-to-directory ownership metadata, including parsing, writing, naive generation, inverted indexing, and freshness checks.

## Important APIs/Data Structures
- `subsystem_info = subsystem list`
- `Subsystem of (dir * maintainers) * (dir * maintainers) list`
- `mk_inverted_index_subsystem`, `subsystem_to_assoc`, `subsystem_to_hash`, `all_dirs_from_subsystem_info`
- `unparse_subsystem_info`, `parse_subsystem_info`
- `generate_naive_subsystem_info`, `check_up_to_date`

## Control Flow
The parser accepts a sectioned text format where top-level subsystem directories and maintainer lists are followed by indented subdirectories with their own maintainer lists. The naive generator groups input directories by their first two path components when possible, making a top-level subsystem with subdirectories beneath it. `check_up_to_date` compares directory-set differences between a current file and a generated one and reports additions/removals.

## Dependencies
It depends on `Common` for file I/O, splitting, set-like list operations, and regex helpers.

## Integration Points
The `.mli` notes use by `tools/meta_files` and `tools/split_patch`. The inverted index and hash forms suggest consumers need fast lookup from a changed directory to its top-level subsystem metadata.

## Risks
The naive generator infers grouping from path prefixes only and assigns empty maintainer strings, so generated metadata is only a starting point. Parsing is format-sensitive and will fail on deviations from the expected `dir : emails` syntax.

## Test/Build Signals
This module is likely validated indirectly by metadata-management tools. Build-time checking ensures the text-format helpers and data-model definitions stay aligned.
