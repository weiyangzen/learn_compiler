# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/tools/interface_tools.ml

## Purpose
This module provides small compatibility and utility helpers used by the `stdcompat` tooling, especially the interface generator. It reimplements lightweight `Option`, `Version`, `Buffer`, and `String` helpers and exposes a parser entrypoint for OCaml interface files.

## Important APIs/Data Structures
- `Option` module:
  - `map`, `equal`, `exists`, `some`, `iter`, `filter`
  - Used as a local compatibility layer to avoid depending on newer standard-library `Option` APIs.
- `Version.t = { major; minor; patch }`:
  - `mk`, `compare`, `equal`, `hash`
  - `of_string`: parses version text by taking the last space-delimited token and splitting on dots.
  - `to_string`: formats with configurable separator and optional patch display, preserving old OCaml formatting quirks like zero-padded minors for pre-5.x versions.
- `signature_of_in_channel ?filename in_channel`:
  - Builds a `Lexing.lexbuf`, optionally sets the filename, and parses a `Parsetree.signature` through `Parse.interface`.
- `Buffer` extension:
  - `add_channel_no_wait`
  - `add_channel_to_the_end`
  - `suffix_of_length`
  - `has_suffix`
- `String` extension:
  - `suffix_of_length`, `has_suffix`
  - `prefix_of_length`, `has_prefix`
  - `suffix_from`

## Control Flow
1. Callers use `Version.of_string` to normalize textual OCaml versions into a comparable record.
2. Parsing callers route interface input through `signature_of_in_channel`, which wraps compiler-libs parsing setup.
3. Buffer helpers implement chunked reads from channels and suffix checks, allowing higher-level tooling to consume subprocess or file output incrementally.
4. String helpers provide prefix/suffix slicing without repeated inline utility code across the tool directory.

## Dependencies
- OCaml compiler-libs parser modules: `Lexing`, `Parse`, `Parsetree`.
- Standard library modules `Buffer`, `String`, and `Hashtbl`.
- No project-specific dependency beyond users such as `interface_generator.ml`.

## Integration Points
- `interface_generator.ml` uses `Option` equality/filtering, `Version` parsing/formatting/comparison, and interface parsing.
- The module acts as a local backport/normalization layer so the rest of the tooling can use a uniform API across older OCaml compilers.

## Risks
- `Version.of_string` assumes a small set of version string shapes and uses `assert false` for unexpected splits, so malformed or future formats can crash the tool.
- `suffix_of_length` and `prefix_of_length` assume callers already validated bounds.
- Local shadowing of standard modules can confuse maintainers if they assume stdlib semantics instead of these compatibility variants.

## Test/Build Signals
- The module is small and deterministic, so its main validation signal is whether higher-level generators parse interfaces and compare versions correctly.
- The commented-out interpreter helpers suggest earlier or planned subprocess-based version detection that is currently not part of the active build path.
