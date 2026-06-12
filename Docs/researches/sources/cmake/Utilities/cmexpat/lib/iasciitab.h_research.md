# Research: sources/cmake/Utilities/cmexpat/lib/iasciitab.h

## Purpose
This header provides an alternate ASCII classification table fragment for Expat in which carriage return (`0x0D`) is treated as generic whitespace (`BT_S`) instead of a dedicated CR token. It supports tokenizer contexts that want XML-space handling without CR-specific normalization behavior.

## Important APIs/data structures
- A 128-entry byte classification fragment for `0x00` through `0x7F`.
- Uses the same `BT_*` category vocabulary as `asciitab.h`.
- The defining comment documents the core semantic difference: `0xD` is `BT_S` here rather than `BT_CR`.

## Control flow
- No direct runtime logic exists here.
- Parser/tokenizer code indexes the combined byte-type table at runtime and receives whitespace classification for carriage return rather than a distinct CR token.
- The practical result is altered downstream control flow in the including tokenizer logic, not in this file itself.

## Dependencies
- Requires the including context to define the `BT_*` constants and wrap the fragment into an actual array.
- Paired conceptually with `asciitab.h`; the two are alternatives, not independent full implementations.

## Integration points
- Used in Expat tokenization paths that need "internal ASCII table" behavior where CR should collapse into generic space handling.
- Works with `utf8tab.h` and other table fragments as part of the library's byte-classification machinery.

## Risks
- The one-byte semantic difference from `asciitab.h` is easy to miss but can materially affect newline normalization or token boundary logic.
- Like the other table fragments, misuse outside the intended include context can break compilation.

## Test/build signals
- Build signal: successful assembly of tokenizer tables using this fragment.
- Functional signal: XML inputs with carriage returns are the key differentiator; behavior around CR handling indirectly validates the table selection.
- Regression signal: line-ending normalization tests are the most sensitive coverage for this file.
