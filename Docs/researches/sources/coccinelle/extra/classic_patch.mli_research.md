# Research: sources/coccinelle/extra/classic_patch.mli

## Purpose
This interface exposes a minimal patch representation and parse/unparse operations for Git-style patch files.

## Important APIs/Data Structures
- `type patch = patchitem list`
- `type patchitem = File of filename * string * string list`
- `parse_patch`
- `unparse_patch`

## Control Flow
The interface intentionally works at file-chunk level instead of hunk level. That keeps callers focused on patch partitioning or regrouping rather than diff semantics.

## Dependencies
It depends on `Common` for the `filename` alias.

## Integration Points
Tools that need to split or rewrite patch files can depend on this signature without learning the internal parser details.

## Risks
The narrow representation hides assumptions about patch format and path equality that only the implementation documents through behavior.

## Test/Build Signals
Compilation checks are simple. Useful runtime coverage comes from round-tripping actual Git diffs through parse and unparse.
