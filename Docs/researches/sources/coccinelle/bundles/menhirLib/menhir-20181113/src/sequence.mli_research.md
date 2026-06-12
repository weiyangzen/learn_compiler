# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/sequence.mli

## Purpose
This interface exposes the persistent sequence abstraction that trades cheap concatenation for delayed linear flattening.

## Important APIs/Data Structures
- Abstract `type 'a seq`
- Operations: `empty`, `singleton`, `append`, `elements`, `concat`, `first`
- The comment on `first` documents the nonempty precondition explicitly.

## Control Flow
- Interface-only file. The observable behavior is construction by concatenation and later extraction via `elements` or `first`.

## Dependencies
- Polymorphic and standalone.
- Suitable as a small utility signature for other Menhir passes.

## Integration Points
- Lets clients accumulate sequences efficiently without depending on the concrete tree representation.
- Abstract type leaves room for future representation changes.

## Risks
- `first` has a semantic precondition not enforced by the type system.
- The interface does not communicate complexity beyond comments, so misuse could assume list-like performance in all directions.

## Test/Build Signals
- Very small API surface and abstract type are both signs of deliberate encapsulation.
