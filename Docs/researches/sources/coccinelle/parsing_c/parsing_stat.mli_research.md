# Research: sources/coccinelle/parsing_c/parsing_stat.mli

## Purpose
This interface exposes parser statistics structures, reporting utilities, and the full set of global heuristic counters used by the parsing subsystem.

## Important APIs/Data Structures
- `parsing_stat` record and `default_stat`.
- Reporting functions: `print_parsing_stat_list`, `print_recurring_problematic_tokens`.
- Global counters for typedef inference, include handling, macro heuristics, ifdef handling, GCC extensions, define parsing, directive passing, macro expansion, and overall parse failures.

## Control Flow
- The interface implies two layers of statistics:
  - per-file mutable records populated during parsing;
  - process-wide counter refs incremented whenever heuristics fire.

## Dependencies
- Public types depend on `Common.filename`.
- Counter refs are plain `int ref`, making the interface easy for multiple modules to mutate directly.

## Integration Points
- `parse_c.ml` consumes the `parsing_stat` record APIs.
- `parsing_hacks.ml` and potentially other parser helpers mutate the exposed counters directly.
- Reporting tools can print both aggregate file stats and recurring-token diagnostics.

## Risks
- The interface exports many mutable globals, which makes correctness depend on disciplined reset/reporting conventions outside this module.
- Adding counters requires keeping interface and implementation association lists in sync.

## Test/Build Signals
- The `.mli` serves as the authoritative catalog of tracked parser heuristics.
- No reset or test helper is exposed, so instrumentation lifecycle is left to callers.
