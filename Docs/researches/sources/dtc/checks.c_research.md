# Research: sources/dtc/checks.c

## Purpose
Implements dtc’s structural, semantic, and style validation framework for parsed device trees. It also performs several tree fixups, such as resolving phandle/path references and pruning omit-if-unused nodes.

## Important APIs/Data Structures
- `struct check` describes one validation item: name, callback, optional data payload, severity flags, status, and prerequisite checks.
- Macros `WARNING`, `ERROR`, and `CHECK` declare checks and their prerequisite graph.
- `run_check()` executes prerequisites first, then recursively walks nodes with `check_nodes_props()`.
- `check_msg()`, `FAIL`, and `FAIL_PROP` centralize diagnostics with source-location reporting.
- Major helper families cover string/cell type checks, naming rules, phandle validation, bus-specific validation, interrupt-property validation, graph endpoint validation, and provider-cell parsing.
- `check_table[]` is the authoritative registry used by option parsing and execution.

## Control Flow
- `process_checks()` iterates `check_table`, runs enabled checks, and aborts unless `force` is set when any error-class check fails.
- Each check callback receives the current `dt_info` and node; many inspect properties and children recursively.
- Some “checks” mutate state rather than only report: `fixup_addr_size_cells()` stores inherited cell counts, `fixup_phandle_references()` writes resolved phandles into property values, `fixup_path_references()` inserts resolved paths, and `fixup_omit_unused_nodes()` deletes nodes.
- `parse_checks_option()` toggles warning/error enablement by check name, including propagating changes through prerequisite relationships.

## Dependencies
- Uses core tree/query helpers from `dtc.h` and source-location formatting from `srcpos.h`.
- Depends on prior parser output populating labels, markers, properties, nodes, and `fullpath` values.
- Encodes libfdt cell-width assumptions via `cell_t` and endian helpers.

## Integration Points
- Called from `dtc.c` after parsing/loading and before output generation.
- Directly influences later phases by mutating phandles, paths, bus metadata, and node deletion state.
- Option flags `-W` and `-E` map into `parse_checks_option()`, so CLI behavior is largely defined here.

## Risks
- This file mixes validation with mutation, so ordering and prerequisites are critical; a missing prereq can produce misleading diagnostics or corrupt fixups.
- Many checks encode binding conventions and style guidance; upstream binding evolution can turn current warnings into false positives.
- Overlay/plugin mode has many special cases. External-reference handling intentionally relaxes some failures, which is easy to regress.
- `check_table` is a manual registry; adding a new check without registering it makes it inert.

## Test/Build Signals
- Built into the main `dtc` binary through `Makefile.dtc`.
- The CI files ensure dtc builds and test suites run, so this validator is on the critical path for both parsing and output generation.
- CLI options documented in `dtc.c` (`-W`, `-E`, `-f`) directly exercise the behavior defined here.
