# Research: sources/cmake/Source/cmNinjaLinkLineDeviceComputer.h

## Purpose
Declares the Ninja-specific device-link-line computer used for CUDA or other device-link contexts.

## Important APIs/data structures
- Constructor accepts output conversion context, state directory, and a `cmGlobalNinjaGenerator`.
- Copy and assignment are deleted.
- Overrides `ConvertToLinkReference`.
- Private state is the stored Ninja global generator pointer.

## Control flow
- The header shows a direct specialization model parallel to `cmNinjaLinkLineComputer`, but for the device-link base class.

## Dependencies
- Depends on `cmLinkLineDeviceComputer` and forward declarations of the Ninja/global output types.

## Integration points
- Expected to be instantiated by Ninja backend code during device-link command construction.

## Risks
- The one-method specialization surface keeps the class simple but makes it easy for future behavior differences to be overlooked if ordinary and device paths diverge.

## Test/build signals
- Build checks include override correctness and deleted-copy semantics.
- Runtime tests should confirm that device-link references are converted through the Ninja path policy.
