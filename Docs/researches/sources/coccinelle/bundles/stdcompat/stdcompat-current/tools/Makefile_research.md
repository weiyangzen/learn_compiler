# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/tools/Makefile

## Purpose
This Makefile builds the support binaries under `tools/` that dump and generate interface snapshots. It centralizes compiler discovery, package flags, dependency generation, and the rules for producing `interface_dumper` and `interface_generator`.

## Important APIs/data structures
Important build variables include `OCAMLFIND`, `OCAMLC`, `OCAMLOPT`, `OCAMLDEP`, `OCAMLFLAGS`, `OCAMLLDFLAGS`, `OCAMLBEST`, and `CMOX`. The notable data-like definition is `MODULES := interface_tools.ml interface_dumper.ml interface_generator.ml`, which drives dependency generation and compilation targets.

## Control flow
The file first probes whether `ocamlfind` is available, then falls back to direct compiler binaries if needed. It next validates compiler presence, chooses bytecode versus native build preference, and uses `.depend` inclusion to wire incremental builds. Target flow then splits between `all`, `clean`, and pattern rules for `.cmi`, `.cmo`, and `.cmx` outputs before linking the final utilities.

## Dependencies
Build-time dependencies include OCaml compiler binaries, `ocamlfind` when available, and the `unix` plus `compiler-libs.common` packages through `OCAMLFLAGS`. The make logic also depends on companion modules such as `interface_tools.ml`, `interface_dumper.ml`, and `interface_generator.ml` existing beside the Makefile.

## Integration points
This file is the local entry point for regenerating versioned interface snapshots. `dump_interfaces.sh` expects `./interface_dumper` to exist, so this Makefile sits directly on the path between source-tool changes and refreshed files under `interfaces/<version>/`.

## Risks
The compiler-detection branches are pragmatic but brittle: path differences, missing packages, or silent fallbacks from native to bytecode can change performance or behavior unexpectedly. The hard-coded module list is another maintenance risk because new tool modules will be ignored until the Makefile is updated.

## Test/build signals
Successful `make all` is the clearest build signal because it proves dependency discovery, compilation, and linking all work. The presence of `.depend` generation and separate native/bytecode selection also indicates this tooling is expected to run across a range of developer environments rather than one pinned CI image.
