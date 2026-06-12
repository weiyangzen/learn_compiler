# Research: sources/cmake/Utilities/cmcppdap/include/dap/traits.h

## Purpose
This header supplies the compile-time introspection utilities that make `Session`'s typed handler API work with functions, lambdas, and function objects.

## Important APIs/Data Structures
- `NthTypeOf`, `ParameterType`: indexed access into parameter packs or inferred signatures.
- `IsTypeOrDerived`, `EachIsTypeOrDerived`: inheritance-aware compatibility checks.
- `Signature` and `SignatureOf`: normalize free functions, methods, and lambdas into a common signature description.
- `HasSignature`, `CompatibleWith`: predicate aliases used to validate handler shapes.
- `EnableIf`, `EnableIfIsType`, `EnableIfHasSignature`: convenience SFINAE helpers.

## Control Flow
There is no runtime control flow. Compile-time flow is:
1. Infer a callable's signature via `SignatureOf`.
2. Compare inferred parameter tuples against an expected callable form.
3. Enable or disable template overloads based on those predicates.

## Dependencies
- `<tuple>`
- `<type_traits>`

## Integration Points
- `session.h` is the primary consumer, using these traits to select request/event registration overloads and infer request/response types from handler signatures.
- Any future typed API in `cmcppdap` can reuse the same callable introspection layer.

## Risks
- The helpers decay parameter types, so const/reference qualifiers are intentionally erased from compatibility checks.
- Diagnostics for failed SFINAE selection can still be difficult to interpret when handlers are only slightly mismatched.
- `CompatibleWith` ignores return types by design; callers must rely on higher-level overload selection to reject semantically wrong handlers.

## Test/Build Signals
- There is no dedicated test file in the listed subset.
- Confidence comes from successful compilation and use inside [session.h](/home/sansha-2/Github/learn_compiler/sources/cmake/Utilities/cmcppdap/include/dap/session.h), whose overload set would break quickly if these traits regressed.
