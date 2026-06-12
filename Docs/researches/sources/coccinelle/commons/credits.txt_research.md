# Research: sources/coccinelle/commons/credits.txt

## Purpose
`credits.txt` records third-party acknowledgements for code or ideas incorporated into the `commons` directory. It provides lightweight attribution distinct from formal licensing text.

## Important APIs/data structures
- No programmatic APIs or data structures.
- The substantive content is a contributor list naming:
  - Richard Jones for `dumper`;
  - Brian Hurt and Nicolas Cannasse for `dynArray`;
  - Christophe Troestler for `ANSITerminal`;
  - Sebastien Ferre for a suffix tree module;
  - Jane Street for a backtrace module.

## Control flow
- The file is a flat acknowledgement list with no procedural behavior.
- Its implicit flow is provenance-oriented: identify borrowed components and their contributors.

## Dependencies
- Semantically tied to source files in `commons` and `ocamlextra` that embed or adapt those external components.
- Complements `copyright.txt` and `license.txt` by providing attribution separate from legal grant language.

## Integration points
- Helps maintainers audit origin of utility code.
- Useful to downstream redistributors who need human-readable acknowledgements alongside formal license notices.

## Risks
- The file is brief and may lag behind actual reuse if additional third-party code is imported later.
- Attribution-only files do not replace per-file license notices, so relying on this file alone would be insufficient for compliance.

## Test/build signals
- No tests or build steps.
- Its existence signals that `commons` is assembled from both original and imported helper code rather than being purely greenfield.
