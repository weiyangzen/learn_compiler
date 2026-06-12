# Research: sources/cargo/src/cargo/core/compiler/lto.rs

## Purpose
This file computes how each compilation unit should participate in link-time optimization. It translates profile settings, crate types, host/target distinctions, and graph sharing into concrete rustc-side requirements such as full LTO, bitcode-only output, object-only output, or embedded bitcode plus objects.

## Important APIs and Data Structures
`Lto` is the key enum with `Run`, `Off`, `OnlyBitcode`, `ObjectAndBitcode`, and `OnlyObject`. The entry point is `generate`, which returns a `HashMap<Unit, Lto>`. Supporting helpers are `needs_object`, `lto_when_needs_object`, and the recursive `calculate`.

## Control Flow
`generate` starts from build roots and assigns each root an initial LTO requirement from its profile and output crate types. It then recursively calls `calculate` over the unit graph. `calculate` derives the current unit’s effective crate types, normalizes special modes like tests and doctests, disables LTO for host units, and then combines the unit’s own profile with the parent’s downstream requirements. If a shared dependency is reached through multiple parents, the merge step upgrades the stored value when necessary, for example from `OnlyObject` plus `OnlyBitcode` to `ObjectAndBitcode`. Recursion continues through dependency edges using the merged requirement so transitive consumers inherit the strongest needed guarantees.

## Dependencies
The module depends on compiler planning types `BuildContext`, `CompileMode`, `CrateType`, and `Unit`, plus profile LTO settings from `crate::core::profiles`. It returns `CargoResult<HashMap<Unit, Lto>>`, although the computation itself is mostly graph traversal and value merging.

## Integration Points
The computed map is consumed later by compilation planning and fingerprinting. In `fingerprint/mod.rs`, the selected `Lto` value contributes to the profile hash, ensuring LTO mode changes invalidate stale build artifacts.

## Risks
The merge logic is subtle because a single unit can be shared between LTO and non-LTO roots. The chosen upgrade path to `ObjectAndBitcode` is necessary for correctness but increases work and disk usage. Host builds are forcibly downgraded to `OnlyObject`, which matches Cargo’s current policy but could become restrictive if host-side LTO expectations ever change.

## Test and Build Signals
There are no inline tests in this file. Runtime signals are indirect: changes here alter rustc flags, output artifact composition, and fingerprint invalidation when profile or graph structure changes.
