# Research: sources/distcc/bench/actions.py

## Purpose
`actions.py` defines the benchmark phase model and the logic for filtering requested phases based on cache/force settings.

## Important APIs/Data Structures
- `all_actions` is a list of `(name, default, description)` tuples.
- `project_actions` identifies phases that run once per project rather than once per compiler/build configuration.
- `default_actions` is derived from entries where `default` is true.
- Public functions are `action_help`, `parse_opt_actions`, and `remove_unnecessary_actions`.

## Control Flow
CLI parsing in `benchmark.py` uses `parse_opt_actions` to validate a comma-separated action list. Before each project/build, `remove_unnecessary_actions` removes actions that can be skipped based on `force`, prior download state, and prior configure state, then splits the remaining set into project-scoped and build-scoped actions.

## Dependencies
- Pure Python logic only; no external modules beyond built-ins.

## Integration Points
- Directly consumed by `benchmark.py` and indirectly shapes `Project.pre_actions` and `Build.build_actions`.
- Encodes the semantics behind the `-a/--actions` and `-f/--force` CLI flags.

## Risks
- Action names are stringly typed across modules.
- The skip logic is compact but implicit; changing action ordering or semantics elsewhere can silently invalidate assumptions here.

## Test/Build Signals
There are no direct tests. Correctness is observed indirectly when benchmark runs avoid redundant download/configure work without skipping required phases.
