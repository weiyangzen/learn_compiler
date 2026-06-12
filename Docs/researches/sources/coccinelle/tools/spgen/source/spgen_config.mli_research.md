# Research: sources/coccinelle/tools/spgen/source/spgen_config.mli

## Purpose
Defines the config-parsing interface for local rule metadata, defaults, and future global settings.

## Important APIs/Data Structures
- `parse_local`
- `parse_default`
- `parse_global`

## Control Flow
The interface separates per-script local config from global defaults and documents the accepted config syntax at a high level.

## Dependencies
Depends on `User_input.t` and primitive tuples for global settings.

## Integration Points
Used by `spgen.ml` to gather configuration before any rule generation starts.

## Risks
The interface promises `parse_global`, but the implementation currently hardcodes results, so callers should not expect real global-config parsing yet.

## Test/Build Signals
Local config consumers compiling and regression tests using `.config` fixtures are the main signals.
