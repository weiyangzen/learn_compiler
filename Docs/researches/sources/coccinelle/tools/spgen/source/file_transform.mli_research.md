# Research: sources/coccinelle/tools/spgen/source/file_transform.mli

## Purpose
Defines the public interface for streaming and rewriting an original SmPL file during `spgen` output generation.

## Important APIs/Data Structures
- `print ~context_mode ~file_name ~preface ~virtuals ~ordered_rules out_channel`

## Control Flow
The signature documents the major policy split: patch mode rewrites rule names/dependencies, while context mode removes original context rules because generated versions supersede them.

## Dependencies
Depends on `Ast0_cocci.parsed_rule` for the ordered source-to-generated rule mapping.

## Integration Points
Called once from `Spgen.run` before generated context and script sections are appended.

## Risks
Because printing and transformation are fused, partial output can already exist if an exception is raised mid-stream.

## Test/Build Signals
Consumer compilation plus end-to-end output comparisons are the real validation points.
