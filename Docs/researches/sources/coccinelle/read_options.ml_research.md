# Research: sources/coccinelle/read_options.ml

## Purpose
Reads `.cocciconfig` files and merges configured `spatch` options with command-line arguments.

## Important APIs/Data Structures
Main exported logic is `read_options`. Internal helpers include `get_home`, `split_at_spaces`, `read_to_header`, `parse_file`, `process_arglist`, `check_one`, and `unoption`.

## Control Flow
`parse_file` scans for section headers, accepts only `[spatch]`, and accumulates repeated `options = ...` lines into ordered option lists. `read_options` then checks up to three candidate config locations, parses those that exist, and combines their option lists with the original argument list through `process_arglist`.

## Dependencies
Uses `Sys`, `Str`, file I/O primitives, and standard list processing.

## Integration Points
This module sits near startup, shaping the effective `spatch` invocation flags based on user, current-directory, and target-directory configuration files.

## Risks
Parsing is intentionally permissive and line-oriented, with comments in the code noting it is “not very robust.” It only supports the `spatch` section and `options` attribute, and it rejects multiline values.

## Test/Build Signals
Compilation is straightforward. Useful behavioral tests should cover precedence across home/current/target directories, repeated `options` lines, malformed headers, and unsupported attributes.
