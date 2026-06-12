# Research: sources/coccinelle/bundles/pcre2/pcre2-ocaml/lib/Makefile

## Purpose
Local build helper for the PCRE2 OCaml library directory, with explicit support for generating a compilation database for C tooling.

## Important APIs/Data Structures
- `TARGETS = pcre2.cma libpcre2_stubs.a`.
- Targets: `all`, `clean`, `compile_commands.json`, `clean-compile-commands`.
- `compile_commands.json` is generated from `dune rules | dune-compiledb`.

## Control Flow
`all` first ensures the compilation database exists, then builds the library targets with Dune. Cleaning removes both Dune artifacts and the generated compilation database.

## Dependencies
Depends on Dune, `dune-compiledb`, and library source/config files.

## Integration Points
Supports editor/indexer tooling for the C stub portion of the binding in addition to normal OCaml library builds.

## Risks
The compilation-database target adds an extra tool dependency that ordinary Dune builds do not need. If dune rule output format changes, this helper can break independently of the library build.

## Test/Build Signals
Successful creation of `pcre2.cma`, `libpcre2_stubs.a`, and `compile_commands.json` is the main signal.
