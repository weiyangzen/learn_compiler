# Research: sources/gcc/libgcc/mkmap-symver.awk

## Purpose
Generates an ELF/Solaris-style symbol version map for `libgcc` from `nm` output plus a simplified symbol-version script. It preserves version inheritance and excludes undefined symbols that are absent from the built objects.

## Important APIs/data structures
- State machine over `nm` and version-script phases.
- Associative arrays `def[]`, `libs[]`, `inherit[]`, `symbols[]`, `ver[]`, and `done[]`.
- Main recursive emitter `output(lib)`.

## Control flow
The script reads defined symbols from `nm` input until `%%`, normalizing away version suffixes and optionally stripping leading underscores. It then parses version blocks, `%inherit`, and `%exclude` directives, recording which symbol belongs to which version node. In `END`, it validates that at least one symbol was seen, recursively emits inherited version nodes before dependents, prints `global:` entries for defined/exported symbols, and collapses empty nodes by forwarding their children to inherited parents.

## Dependencies
- AWK runtime.
- Stable input format from build tooling.

## Integration points
- Used when producing ELF shared libraries with symbol versioning.
- Bridges raw object-file symbol presence with human-maintained version scripts.

## Risks
- Empty-version collapsing changes inheritance chains implicitly.
- Input mismatches or a broken `nm` install trigger hard failure (`No symbols seen`).
- Ordering and duplicate symbol assignments matter because the last visible assignment takes effect.

## Test/build signals
- Build signal is generation of a linker-accepted version map with the expected inheritance structure.
- Link/runtime validation comes from correct symbol visibility/version tags in the resulting shared object.
