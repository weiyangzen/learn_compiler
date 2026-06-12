# Research: sources/cmake/Source/cmLinkLineDeviceComputer.cxx

## Purpose
Implements CUDA device-link specific link-line generation and the predicate that decides whether a target requires a device-link step.

## Important APIs/Data Structures
- `ComputeRequiresDeviceLinking(...)` and `ComputeRequiresDeviceLinkingIPOFlag(...)` inspect linked static libraries for CUDA separable compilation and IPO conditions.
- `ComputeLinkLibraries(...)` overrides the base behavior to emit a deduplicated, device-link-safe subset of link items.
- Free function `requireDeviceLinking(...)` combines toolchain, target-type, property, closure-language, and link-information checks.
- Helper `cmLinkItemValidForDevice(...)` filters accepted non-path flags.

## Control Flow
The override walks link items once, skipping unsupported target types and already-resolved static libs, allowing only absolute `.o/.obj/.a/.lib` paths or selected `-l/-L/--library` style items, ignoring `-framework Name` pairs, and deduplicating emitted tokens in a `std::set`. `requireDeviceLinking` first checks whether CUDA and a device-link phase exist, honors explicit `CUDA_RESOLVE_DEVICE_SYMBOLS`, then decides based on closure languages and either target properties or dependency inspection.

## Dependencies
Depends on `cmComputeLinkInformation`, `cmGeneratorTarget`, `cmGlobalGenerator`, `cmLocalGenerator`, `cmLinkItem`, `cmStateDirectory`, and `cmValue`.

## Integration Points
This file is the CUDA-specialized override of generic link-line generation and is used when a target needs a separate device-link pass.

## Risks
The accepted item filter is intentionally narrow; unsupported flags are silently dropped for device linking. Device-link necessity is driven by several target properties and language-closure conditions, so corner cases are easy to miss.

## Test/Build Signals
Important coverage includes explicit `CUDA_RESOLVE_DEVICE_SYMBOLS`, separable compilation on static-library deps, IPO flag checks, framework-argument skipping, deduplication of static libs, and no-op behavior when CUDA support or a device-link phase is absent.
