# Research: sources/cmake/Source/cmNinjaLinkLineDeviceComputer.cxx

## Purpose
Implements the Ninja-specific adapter for CUDA/device link-line reference conversion.

## Important APIs/data structures
- Class: `cmNinjaLinkLineDeviceComputer`, derived from `cmLinkLineDeviceComputer`.
- Methods implemented: constructor and `ConvertToLinkReference`.
- Stores a `cmGlobalNinjaGenerator const* GG`.

## Control flow
- Constructor initializes the device-link base class with output/state context and stores the Ninja generator pointer.
- `ConvertToLinkReference` simply rewrites the incoming library/reference path with `ConvertToNinjaPath`.

## Dependencies
- Depends on `cmGlobalNinjaGenerator` and `cmLinkLineDeviceComputer`.

## Integration points
- Used by Ninja-based CUDA/device-link generation so that device linker inputs follow Ninja path formatting just like ordinary link lines.

## Risks
- Thin wrapper; most risk sits in the correctness of shared base logic and `ConvertToNinjaPath`.
- Divergence between ordinary and device link path handling would show up here quickly because the implementation is intentionally mirrored.

## Test/build signals
- Coverage should ensure CUDA/device link inputs are rendered consistently with ordinary Ninja link inputs.
- Build signals are mainly correct inheritance and override wiring.
