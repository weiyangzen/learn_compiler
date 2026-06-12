# Research: sources/cmake/Tests/RunCMake/FileAPI/codemodel-v2-data/projects/codemodel-v2.json

## Purpose
This fixture captures the project record for `codemodel-v2` under the codemodel v2 File API response. It asserts parent/child project relationships, maps the project to 6 source directory pattern(s), and partitions 14 concrete target ids plus 1 abstract target ids while naming 9 child projects.

## Important APIs/Data Structures
Project records use a compact schema: `name`, `parentName`, `childNames`, `directorySources`, `targetIds`, and `abstractTargetIds`. The target-id arrays are regex patterns rather than literal ids, which lets the fixture tolerate generator-specific hashes while still asserting project membership.

## Control Flow
The record starts at a project name, optionally descends into `childNames`, then maps the project to contributing directories and finally to concrete versus abstract target-id collections. The fixture control flow is structural rather than executable: consumers use it to stitch project hierarchy before resolving target objects.

## Dependencies
This record depends on directory fixtures and target fixtures rather than embedding them. `directorySources` must match directory records elsewhere, while each regex in `targetIds` and `abstractTargetIds` is resolved against the target-object set returned by the same codemodel query.

## Integration Points
The project record is the join point between directory fixtures and target fixtures. Its directory regexes are meant to align with `directorySource` or directory-node `source` values, while its target-id arrays should correspond to `id` fields in target fixtures for the same project namespace.

## Risks
The biggest risk is silent drift between project membership and the actual target set. Because ids are stored as regex patterns, a schema change in id formatting or a renamed subdirectory can break resolution even when the high-level project name still looks correct.

## Test/Build Signals
The primary signal is structural consistency: the project name, parent name, directory regexes, and target-id counts must stay aligned with the corresponding directory and target fixtures. Because the fixture is pure data, build breakage typically shows up as a mismatched codemodel JSON comparison rather than a compiler failure.
