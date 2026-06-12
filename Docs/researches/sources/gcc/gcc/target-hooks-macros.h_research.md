# Research: sources/gcc/gcc/target-hooks-macros.h

## Purpose

`target-hooks-macros.h` is a macro adapter layer for GCC's target hook definition system. It standardizes helper macros that the hook-definition files use to describe hook members, nested hook vectors, and optional data-only entries independent of the concrete consumer that is generating declarations, initializers, or documentation.

## Important APIs/data structures

- Required includer-provided macros: `DEFHOOK(NAME, DOC, TYPE, PARAMS, INIT)` for function hooks and `DEFHOOKPOD(NAME, DOC, TYPE, INIT)` for data hooks.
- Optional default `DEFHOOKPODX(NAME, TYPE, INIT)`, which aliases documentation from the previous hook and expands to `DEFHOOKPOD(NAME, 0, TYPE, INIT)`.
- `HOOKSTRUCT(FRAGMENT)`, a customization point that lets includers wrap hook fragments inside `struct gcc_target` or a nested sub-struct arrangement.
- `HOOK_VECTOR_1`, `HOOK_VECTOR`, and `HOOK_VECTOR_END`, which open and close nested struct declarations used to group hook families under one member.
- `C90_EMPTY_HACK`, an empty macro used to avoid C90 problems with empty macro arguments when closing top-level hook structures.

## Control flow

There is no runtime control flow. Preprocessor control flow sets defaults only when the includer has not already supplied alternatives. Consumers then include this file before processing hook tables, allowing the same hook-description source to generate different products such as structure declarations, initializers, or documentation-related artifacts.

## Dependencies

- Depends on the including file to define `DEFHOOK` and `DEFHOOKPOD`; without them the layer is incomplete by design.
- Intended to be used by other hook-definition headers and generators rather than standalone translation units.
- Documentation comments refer to GCC's target hook documentation workflow and `tm.texi.in`, though those are policy dependencies rather than code dependencies.

## Integration points

- Serves as infrastructure for GCC's hook metaprogramming: one hook-description source can be re-included with different macro bindings to emit different representations.
- Supports nested hook grouping through `HOOK_VECTOR*`, which affects the layout of `gcc_target` and related hook container types.
- Provides a compatibility/default layer so older includers need define only the minimal macro set.

## Risks

- Because behavior is entirely macro-based, subtle includer differences can reshape emitted structs or initializers without obvious local diagnostics.
- Documentation suppression conventions (`""`, `"*"`, and `0`) are encoded by macro protocol rather than type safety, so misuse can silently affect generated docs or hook metadata.
- The file assumes careful repeated-inclusion discipline; accidental inclusion in the wrong macro environment can generate malformed declarations.

## Test/build signals

- Successful compilation of generated hook declarations and initializers is the main signal that the macro protocol remains consistent.
- Changes here are especially sensitive to target hook generation paths that include the same hook-definition sources multiple times with different macro bindings.
- Documentation-generation or hook-table regeneration workflows provide secondary validation for the `DOC`-string conventions described in the file.
