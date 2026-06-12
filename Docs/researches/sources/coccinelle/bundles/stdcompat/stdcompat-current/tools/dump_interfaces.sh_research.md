# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/tools/dump_interfaces.sh

## Purpose
This shell script regenerates the checked-in standard-library interface snapshots for selected OCaml releases. It loops over compiler switches and module names, invoking `interface_dumper` to write one `.mli` file per module into the corresponding `interfaces/<version>/` directory.

## Important APIs/data structures
The practical API is the script's fixed loop configuration: the outer `for ocaml_version in 5.2 5.1 5.0` chooses compiler switches, while the inner module list enumerates every standard-library module snapshot to generate. Derived variables such as `target_dir`, `module`, and `target` encode the mapping from module name to lowercase filename under `interfaces/`.

## Control flow
Execution is linear: enable `set -e`, iterate versions, create the target directory, iterate modules, derive the output filename, echo it for progress visibility, then run `opam exec --switch=$ocaml_version -- ./interface_dumper $module ocaml >$target`. The commented-out size checks show an earlier control branch for deleting empty outputs, but that path is currently disabled.

## Dependencies
The script depends on Bash, `mkdir`, `tr`, `opam`, an installed switch per listed OCaml version, and a previously built `./interface_dumper` binary in the `tools/` directory. It also assumes the module list matches actual upstream module names available in each selected compiler release.

## Integration points
This is the direct producer for the versioned `.mli` snapshots under `interfaces/5.x/`. It bridges the tooling binaries from `tools/` with the checked-in compatibility data consumed elsewhere in the stdcompat bundle.

## Risks
The script is tightly coupled to local opam switch names and to the hard-coded module/version lists, so environment drift or upstream module changes can silently break regeneration. Because it overwrites snapshot files in place, a partial failure can leave the interface tree in a mixed-version or partially refreshed state.

## Test/build signals
Successful completion across all listed switches is the main signal. The emitted file paths provide lightweight progress tracing, and the resulting non-empty `.mli` outputs under `interfaces/<version>/` are the concrete artifacts that confirm the toolchain, switch configuration, and `interface_dumper` binary are all aligned.
