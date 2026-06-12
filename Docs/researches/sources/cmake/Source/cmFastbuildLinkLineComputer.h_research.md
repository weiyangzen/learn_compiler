# Research: sources/cmake/Source/cmFastbuildLinkLineComputer.h

## Purpose
Declares the Fastbuild-specific specialization of `cmLinkLineComputer`.

## Important APIs/Data Structures
- Inherits from `cmLinkLineComputer`.
- Constructor requires an `cmOutputConverter`, `cmStateDirectory`, and `cmGlobalFastbuildGenerator`.
- Copy/assignment are deleted.
- Overrides `ConvertToLinkReference`.
- Stores `cmGlobalFastbuildGenerator const* GG`.

## Control Flow
The header defines a very narrow specialization point: the base class handles generic link-line computation, while this subclass customizes reference conversion for the Fastbuild backend.

## Dependencies
- `cmLinkLineComputer`.
- Forward declarations for `cmGlobalFastbuildGenerator`, `cmOutputConverter`, and `cmStateDirectory`.

## Integration Points
This class is used wherever the Fastbuild generator needs a link-line computer compatible with the generic generator infrastructure but emitting Fastbuild-native path references.

## Risks
- The raw generator pointer captures a lifetime dependency on the owning Fastbuild generator.
- With only one override, any additional Fastbuild-specific link semantics would need to be added carefully to avoid divergence from the base class contract.

## Test/Build Signals
Compilation validates subclassing against `cmLinkLineComputer`. Runtime tests should instantiate the class through Fastbuild generator paths and verify converted link references.
