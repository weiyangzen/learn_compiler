# Research: sources/automake/m4/options.m4

## Purpose
`options.m4` is a small internal helper layer for tracking Automake option flags at M4 expansion time.

## Important APIs/Data Structures
- Macros: `_AM_MANGLE_OPTION`, `_AM_SET_OPTION`, `_AM_SET_OPTIONS`, and `_AM_IF_OPTION`.
- Options are stored as generated M4 definitions named `_AM_OPTION_<mangled-name>`.

## Control Flow
- `_AM_MANGLE_OPTION` rewrites arbitrary option names into M4-safe identifiers.
- `_AM_SET_OPTION` defines the mangled option marker.
- `_AM_SET_OPTIONS` iterates a whitespace-separated option list and marks each entry.
- `_AM_IF_OPTION` checks whether the marker exists and expands either the yes or no branch.

## Dependencies
- Pure M4; no shell-time execution or external tools.
- Consumed by many other Automake macros such as `init.m4`, `as.m4`, `gcj.m4`, `upc.m4`, `depend.m4`, and `silent.m4`.
- Packaged via `m4/local.mk`.

## Integration Points
- `AM_INIT_AUTOMAKE` uses these helpers to record option lists and branch on options like `no-define`, `no-dependencies`, and tar format selectors.
- Language and feature macros use `_AM_IF_OPTION` to align their behavior with Automake options selected earlier.
- This file is an internal coordination primitive for the macro set.

## Risks
- Because many macros depend on it implicitly, subtle option-mangling changes would have broad effects.
- Options are just M4 definitions, so namespace collisions are possible if mangling rules change.
- The implementation is minimal and easy to underestimate despite its centrality.

## Test/Build Signals
- Correct behavior is visible indirectly through option-controlled branches in many other macros.
- There are no standalone configure messages from this file.
- Regression coverage should include several `AM_INIT_AUTOMAKE([...])` option combinations.
