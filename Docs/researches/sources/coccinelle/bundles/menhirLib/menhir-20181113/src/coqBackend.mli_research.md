# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/coqBackend.mli

## Purpose
Defines the public contract for the Coq back-end generator. The interface intentionally exposes only a functorized `write_all` entry point, hiding the large amount of helper machinery in the implementation.

## Important APIs/Data Structures
- `module Run (T : sig end)` packages generation state behind a fresh functor application.
- `val write_all : out_channel -> unit` writes the complete Coq artifact.

## Control Flow
The interface itself has no executable logic. It signals that clients instantiate `Run` and then call `write_all` once the grammar and automaton side-effect modules have already been initialized.

## Dependencies
The signature is intentionally light and avoids exposing `Grammar`, `Lr1`, or Coq-specific helper types. The implementation supplies those dependencies implicitly through global modules.

## Integration Points
Back-end orchestration code can treat Coq generation as a single write step. The functor boundary is consistent with Menhir modules that use empty functors to sequence side effects or create private memoized state.

## Risks
Because the interface hides all intermediate helpers, consumers cannot selectively reuse parts of the generator. Interface drift would be caught only if `write_all` or functor shape changed.

## Test/Build Signals
Compilation ensures the implementation still provides `Run.write_all`. Integration testing is effectively end-to-end Coq file generation.
