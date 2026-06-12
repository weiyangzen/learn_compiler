# Research: sources/gcc/contrib/check-params-in-docs.py

## Purpose
Compares documented `--param` options in a Texinfo file against the actual parameter list reported by `gcc --help=params`. It reports extra documented items and missing documentation entries, excluding some target-specific or intentionally ignored parameters.

## Important APIs/data structures
- `get_param_tuple(line)`: parses one help-output line into `(name, description)`.
- `target_specific(param)`: filters architecture-scoped params by prefix.
- CLI arguments: `texi_file` and `params_output`.
- Internal sets/maps: `help_params`, `texi_params`, `ignored`, `texi_set`, `params_set`.

## Control flow
The script parses the saved `--help=params` output, keeping top-level two-space-indented parameter lines and mapping each parameter name to its description. It filters out target-specific params, then scans the Texinfo file for `@item`/`@itemx` entries outside `@table @samp` blocks, which often list values rather than actual parameter names.

After building documented and actual parameter sets, it prints any “Extra” documented entries and any “Missing” compiler parameters, including suggested `@item` stubs and their help text. Exit status is `0` only when the sets match after filtering.

## Dependencies
- Standard library: `argparse`, `sys`.
- Input dependency on external pre-generated `gcc --help=params` output.

## Integration points
- Helps keep GCC user documentation aligned with compiler-exposed tuning parameters.
- Likely run by maintainers after adding/removing parameters or editing Texinfo docs.

## Risks
- Parsing is indentation- and formatting-sensitive for both help output and Texinfo.
- Target-specific filtering is based on a hard-coded prefix list and may lag new targets.
- It works on a saved help-output file rather than invoking GCC directly, so stale input is possible.

## Test/build signals
- Exit status `0` indicates doc/help parity after exclusions.
- “Missing” output is directly actionable because it emits candidate `@item` lines and descriptions.
- “Extra” output signals documentation drift or stale manual entries.
