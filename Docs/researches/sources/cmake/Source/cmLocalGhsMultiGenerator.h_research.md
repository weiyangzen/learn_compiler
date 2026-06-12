# Research: sources/cmake/Source/cmLocalGhsMultiGenerator.h

## Purpose

`cmLocalGhsMultiGenerator.h` declares the Green Hills MULTI local generator specialization. It narrows the generic `cmLocalGenerator` contract to the few override points this backend needs: directory generation, per-target intermediate directory naming, and object filename computation.

## Important APIs and Data Structures

- `cmLocalGhsMultiGenerator(cmGlobalGenerator* gg, cmMakefile* mf)`: constructor wiring the backend into the standard local-generator lifecycle.
- `~cmLocalGhsMultiGenerator() override`: virtual cleanup through the base type.
- `void Generate() override`: backend entry point for directory-level generation.
- `std::string GetTargetDirectory(...) const override`: backend-specific target intermediate directory naming hook.
- `void ComputeObjectFilenames(...) override`: backend-specific object-location population hook.
- Inherits all shared state and helper infrastructure from `cmLocalGenerator`, rather than introducing new member data.

## Control Flow

1. A global generator instantiates this type for a directory when the Green Hills MULTI backend is active.
2. Backend generation enters through the overridden `Generate()`.
3. Shared consumers call the overridden `GetTargetDirectory(...)` and `ComputeObjectFilenames(...)` whenever the backend needs Green Hills-specific intermediate layout or object naming.
4. All other behavior falls back to `cmLocalGenerator`, keeping this subclass thin and specialized.

## Dependencies

- Directly depends on `cmLocalGenerator.h` and forward declarations for `cmGlobalGenerator` and `cmMakefile`.
- Indirectly depends on all of `cmLocalGenerator`'s surrounding generator infrastructure because it is a pure specialization, not an independent subsystem.
- `ComputeObjectFilenames(...)` exposes dependency on `cmObjectLocations`, `cmSourceFile`, and `cmGeneratorTarget` through the inherited signature.

## Integration Points

- Acts as the Green Hills MULTI plug-in for the `cmLocalGenerator` abstraction.
- Its override set indicates the backend's primary integration seams:
  - per-directory project emission through `Generate()`,
  - per-target intermediate folder naming through `GetTargetDirectory(...)`,
  - object path shaping through `ComputeObjectFilenames(...)`.
- Because it adds no new state, it relies on the base class for diagnostics, custom commands, install/test script generation, and target/source bookkeeping.

## Risks

- The small surface area is good for maintainability, but it also means backend correctness depends heavily on subtle interaction with inherited base-class behavior that is not visible in this header.
- If future Green Hills requirements need more customization than these three overrides provide, implementers may be tempted to overload behavior through base hooks in ways that are not obvious from this declaration alone.
- Since no backend-specific state is stored here, any hidden assumptions must live in implementation code or in collaborating generators, which can make regressions harder to localize from interface review alone.

## Test and Build Signals

- The declaration suggests a thin-adapter testing strategy: verify that Green Hills directory generation invokes the subclass and that target directories/object filenames follow backend conventions.
- Because there is no additional state, build validation should focus on emitted `.gpj` structure and object naming rather than constructor/destructor side effects.
- No explicit diagnostics or test hooks are declared here; confidence depends on the implementation correctly overriding the three declared extension points.
