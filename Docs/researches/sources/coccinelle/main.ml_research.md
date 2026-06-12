# Research: sources/coccinelle/main.ml

## Purpose
This is the top-level executable entrypoint for `spatch`. It wraps the main CLI driver in the project’s generic boilerplate and prints control-flow matching benchmarks after execution.

## Important APIs/Data Structures
- `start` is initialized by `Common.main_boilerplate`.
- The body calls `Enter.main_with_better_error_report` on `Sys.argv` and then `Ctlcocci_integration.print_bench ()`.

## Control Flow
When the program starts, `Common.main_boilerplate` runs the supplied function. That function converts `Sys.argv` to a list, delegates all real work to `Enter.main_with_better_error_report`, and finally prints benchmark information.

## Dependencies
It depends on `Common`, `Enter`, and `Ctlcocci_integration`. All CLI parsing and execution logic lives elsewhere.

## Integration Points
This file is the executable handoff from the built binary to the large driver in `enter.ml`. Any packaging or install path that invokes `spatch` reaches this module first.

## Risks
Because it is thin, most risks are inherited from `enter.ml`. One subtle point is that benchmark printing is invoked here as well, so duplicate benchmark output behavior depends on the wider boilerplate and driver flow.

## Test/Build Signals
Successful build of the main binary and basic `spatch --help` or `spatch --version` execution validate this entrypoint.
