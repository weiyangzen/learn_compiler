# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/tools/interface_dumper.ml

## Purpose
This module implements the `interface_dumper` executable that interrogates an OCaml toplevel and prints a normalized signature for a requested standard-library module. It is the core regeneration tool behind the checked-in interface snapshots under `interfaces/<version>/`.

## Important APIs/data structures
Important functions include `run_interpreter`, which starts an OCaml interpreter and exchanges phrases with it; `module_type_of_string`, which parses the resulting text into a `Parsetree.module_type`; `refine_signature_item` and `refine_module_type`, which re-inject deprecation warnings into the signature; `remove_self_aliases_of_*`, which normalizes older compiler output; `module_type_of_name`, which drives the full discovery process; and `main`, which handles the CLI. Key data structures come from `Parsetree`, `Location`, `Longident`, and the local `Compiler_version` representation exposed through `Interface_tools.Version`.

## Control flow
Execution starts in `main`, which reads the module name and interpreter command line from `Sys.argv`. `module_type_of_name` then launches an OCaml interpreter with `run_interpreter`, waits for the prompt, parses the compiler banner into a version, constructs a phrase that references the requested stdlib module, and asks the interpreter to print the resulting module type. The returned text is parsed into a typed AST, optionally normalized for pre-4.02 self-alias quirks, refined with deprecation warnings discovered by probing individual values, converted back to a signature, and finally pretty-printed to stdout.

## Dependencies
This implementation depends on `Unix.open_process_full`, OCaml compiler-libs modules such as `Parsetree`, `Pprintast`, `Parse`, `Lexing`, `Location`, `Syntaxerr`, and helpers from the local `Interface_tools` module family. It also relies on an external OCaml toplevel command line being executable and returning a recognizable prompt/banner format.

## Integration points
The tool sits between installed OCaml compiler switches and the repository's checked-in compatibility snapshots. `dump_interfaces.sh` drives it in batch mode, while `Compiler_version` and `Interface_tools` supply the version parsing and string/buffer helpers needed to normalize differences across compiler releases.

## Risks
The implementation is tightly coupled to OCaml toplevel output shape, internal AST constructors, and compiler-version-specific naming conventions such as `Stdlib__Foo` versus lowercase internal names. That makes it powerful but fragile: prompt changes, compiler-libs AST changes, or new stdlib layout changes can break regeneration in ways that only appear when a specific switch is exercised.

## Test/build signals
A successful build through `tools/Makefile` plus successful execution from `dump_interfaces.sh` are the strongest signals. The code also contains implicit validation points: syntax errors are reported to stderr, interpreter shutdown is asserted to exit cleanly, and a final pretty-printed signature must parse and round-trip for the targeted compiler version.
