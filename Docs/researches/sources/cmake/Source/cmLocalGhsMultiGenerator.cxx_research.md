# Research: sources/cmake/Source/cmLocalGhsMultiGenerator.cxx

## Purpose

`cmLocalGhsMultiGenerator.cxx` is the Green Hills MULTI-specific local generator implementation. It is intentionally small because it relies on `cmLocalGenerator` for most shared bookkeeping and only overrides the pieces needed to emit `.gpj`-oriented target structure and Green Hills object naming behavior.

## Important APIs and Data Structures

- `cmLocalGhsMultiGenerator::Generate()`: iterates ordered local targets and delegates per-target emission to `cmGhsMultiTargetGenerator`.
- `GetTargetDirectory(...)`: returns `<target>.dir`, defining the per-target intermediate directory convention used by this backend.
- `ComputeObjectFilenames(...)`: computes `ShortLoc`, `LongLoc`, and install object locations for each source/object pair, with Green Hills-specific duplicate-handling behavior.
- Uses `std::map<cmSourceFile const*, cmObjectLocations>& mapping` as the mutable object-location table for a target.
- Depends on `cmObjectLocations` fields `ShortLoc`, `LongLoc`, and `InstallLongLoc`.
- Calls `cmGeneratorTarget::AddExplicitObjectName(...)` to mark sources whose object names must be treated as explicitly chosen instead of inferred.

## Control Flow

1. `Generate()` asks the global generator for local targets in stable order.
2. It skips targets not participating in the build system via `IsInBuildSystem()`.
3. For each remaining target it constructs a `cmGhsMultiTargetGenerator` and calls `Generate()`, pushing target-specific project-file emission into the dedicated target generator.
4. `ComputeObjectFilenames(...)` is called during target preparation:
   - derive a support-directory prefix,
   - count case-insensitive object-name collisions,
   - compute both short and long object names,
   - force explicit names for custom object names and duplicate cases,
   - normalize duplicate-derived long names by replacing `/` with `_`,
   - populate install object locations via the base helper.

## Dependencies

- Base layer: `cmLocalGenerator`.
- Target model: `cmGeneratorTarget`, `cmSourceFile`, `cmObjectLocation`.
- Backend-specific emitter: `cmGhsMultiTargetGenerator`.
- Global services: `cmGlobalGenerator` for target ordering and language output extensions.
- Utility helpers: `cmSystemTools` and `cmStringAlgorithms`.

## Integration Points

- Integrates upward with `cmGlobalGenerator->GetLocalGeneratorTargetsInOrder(this)` for deterministic target traversal.
- Integrates sideways with `cmGhsMultiTargetGenerator`, which appears to own the actual `.gpj` emission per target.
- Integrates downward with `cmLocalGenerator` object-naming helpers such as `GetCustomObjectFileName`, `GetObjectFileNameWithoutTarget`, and `FillCustomInstallObjectLocations`.
- Mutates `cmGeneratorTarget` state through `AddExplicitObjectName`, which influences later backend behavior and object-path expectations.

## Risks

- Duplicate handling is case-insensitive by design, which is correct for less strict filesystems but can force extra explicit object names even on case-sensitive hosts.
- The implementation uses `const_cast<cmGeneratorTarget*>(gt)` to call `AddExplicitObjectName`, so the method depends on controlled mutation through an otherwise `const` pointer.
- Duplicate-resolution rewrites `/` to `_` in the long object name, which avoids directory separators but can produce less transparent names and increases sensitivity to collisions in flattened paths.
- `ComputeObjectFilenames(...)` assumes `gt` is valid and immediately dereferences it via `GetSupportDirectory()`. Callers that violate that assumption would fail hard.

## Test and Build Signals

- Positive generation signal is straightforward: `Generate()` only succeeds if every in-build target can be handed off to `cmGhsMultiTargetGenerator` without backend-specific failure.
- Object naming behavior is externally visible through emitted project files and object paths, especially when custom object names or same-basename sources exist.
- Explicit duplicate handling and install-location filling are the main correctness signals to verify in build output for this backend.
- The file contains no explicit diagnostics or tests of its own, so failures will mostly surface indirectly through malformed project output, missing objects, or downstream target-generator errors.
