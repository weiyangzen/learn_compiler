# Research: sources/coccinelle/globals/cocciconfig.mli

## Purpose
This interface exposes generated or configured build/runtime constants for the Coccinelle installation, such as version strings, standard file locations, and interpreter settings.

## Important APIs/Data Structures
- Version/build metadata: `version`, `path`, `configure_flags`, `ocaml_version`, `dynlink_is_native`.
- Runtime data locations: `std_iso`, `std_h`, `get_temp_dir_name`.
- Scripting config: `python_interpreter`.

## Control Flow
The interface is configuration-only. Mutable refs like `std_iso`, `std_h`, and `python_interpreter` allow command-line overrides on top of configured defaults.

## Dependencies
It is an interface to build-generated configuration data rather than handwritten logic.

## Integration Points
`enter.ml` reads and overrides these values via `--iso-file`, `--macro-file-builtins`, and `--python`. `env.sh` comments also reference related runtime file discovery.

## Risks
Because the implementation is not in the assigned subset, consumers must trust that generated values are valid for the installation environment. Mutable override refs also mean the effective config can differ significantly from compile-time defaults.

## Test/Build Signals
`--version` output from `enter.ml` directly surfaces several of these values, making that command the most visible runtime validation path.
