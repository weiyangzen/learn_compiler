# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.05/stream.mli

## Purpose
This file is the OCaml 4.05 stdcompat signature snapshot for `Stream`. Defines pull-based streams, parser combinator support, and lazy token consumption primitives. The file is interface-only, so its main role in this repository is to preserve the expected type/export contract rather than to expose implementation details.

## Important APIs/Data Structures
- Export surface: 1 type declarations, 21 values, 0 externals, 2 exceptions, and 0 module/module-type declarations.
- Key declared types: `'a t`.
- Key callable entry points: `from`, `of_list`, `of_string`, `of_bytes`, `of_channel`, `iter`, `next`, `empty`, `peek`, and `junk`.
- Exceptions surfaced directly by the interface: `Failure` and `Error`.

## Control Flow
Consumption is lazy/pull-based: producers expose a token stream and consumers request elements, junk tokens, or parse via stream parser support.

## Dependencies
- signature-visible dependencies stay mostly within core builtin/stdlib types. as a stdcompat interface snapshot, downstream code depends on this exact export surface for OCaml-version compatibility.

## Integration Points
Integrates with lightweight parsing, tokenization, and producer/consumer pipelines that use lazy token demand.

## Risks
Lazy consumption order and parser-side mutation of stream state can make control flow implicit and debugging difficult.

## Test/Build Signals
- Interface compatibility is the primary build signal here: consumers and stdcompat implementations must type-check against this exact `Stream` signature for the `4.05` directory.
- Surface metrics for regression spotting: 1 type declarations, 21 values, 0 externals, 2 exceptions, and 0 module/module-type declarations.
- Explicit compatibility cues in the file: no runtime externals exposed, no deprecation attributes in this snapshot, and no nested functor/module abstractions exposed.
