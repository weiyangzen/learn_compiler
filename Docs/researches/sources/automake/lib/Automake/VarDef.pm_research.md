# Research: sources/automake/lib/Automake/VarDef.pm

## Purpose
Represents one concrete definition of a Makefile variable, including raw text, owner, assignment flavor, formatting policy, and whether Automake has already examined it.

## Important APIs/Data Structures
Exports owner constants `VAR_AUTOMAKE`, `VAR_CONFIGURE`, `VAR_MAKEFILE` and formatting constants `VAR_ASIS`, `VAR_PRETTY`, `VAR_SILENT`, `VAR_SORTED`. Methods include `new`, `append`, `value`, `raw_value`, `type`, `pretty`, `set_owner`, `set_seen`, `seen`, and `dump`.

## Control Flow
`new` rejects user/configure `+=` as an initial assignment and records the definition metadata. `append` folds comments together, strips trailing make comments from the existing value before concatenation, inserts a separator when needed, and upgrades `VAR_ASIS` output to `VAR_PRETTY` to avoid very long lines. `value` derives a normalized logical value by removing comments and trailing continuation backslashes from `raw_value`.

## Dependencies
Uses `Automake::ItemDef` as the metadata base and `Automake::ChannelDefs` for reporting invalid initial `+=`.

## Integration Points
`Automake::Variable` creates and mutates `VarDef` objects during assignment handling, owner promotion, output generation, and “seen” tracking. `Automake::Location` objects stored here determine later warning sites.

## Risks
Comment stripping is intentionally simplistic because make comments are not escapable; callers relying on literal `#` inside raw values must already have encoded them differently. Ownership promotion rewrites stored location, which is useful for diagnostics but loses the original source site of prior ownership.

## Test/Build Signals
The POD contains end-to-end examples for creation, append, owner change, and seen tracking. Formatting constants directly map to output paths in `Variable.pm`, making them a key build-generation contract. Distribution is managed by `sources/automake/lib/Automake/local.mk`.
