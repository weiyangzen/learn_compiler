# Research: sources/cmake/Source/cmQtAutoGenGlobalInitializer.h

## Purpose
This header defines the top-level coordinator for Qt autogen setup. It exposes the small public lifecycle used by CMake generation code and hides the internal caches that map local generators, global aggregate targets, compiler-feature probes, and per-target initializers.

## Important APIs/Data Structures
- `cmQtAutoGenGlobalInitializer` is the owning façade for project-wide Qt autogen setup.
- Nested `Keywords` centralizes all property and extension strings, including `AUTOMOC`, `AUTOUIC`, `AUTORCC`, skip properties, executable override properties, and the `qrc`/`ui` extensions.
- Public API:
  - constructor taking all `cmLocalGenerator` instances
  - `InitializeCustomTargets()`
  - `SetupCustomTargets()`
  - `kw()` accessor for the keyword table
- Private API:
  - `GetOrCreateGlobalTarget(...)`
  - `AddToGlobalAutoGen(...)`
  - `AddToGlobalAutoRcc(...)`
  - `GetCompilerFeatures(...)`
- Key state:
  - `Initializers_` owns one `cmQtAutoGenInitializer` per participating target
  - `GlobalAutoGenTargets_` and `GlobalAutoRccTargets_` map local generators to aggregate utility target names
  - `CompilerFeatures_` caches probed tool capability handles

## Control Flow
- The declared lifecycle is two-phase: discovery happens in the constructor, then callers invoke `InitializeCustomTargets()` and `SetupCustomTargets()`.
- `friend class cmQtAutoGenInitializer;` reveals a tight collaboration pattern where per-target initializers call back into the global coordinator to share target registration and compiler-feature probing.
- The interface is intentionally narrow; most complexity is hidden in the private helpers and in the owned initializer objects.

## Dependencies
- Depends on `cmQtAutoGen` config-string templates and `CompilerFeaturesHandle`.
- Uses forward declarations for `cmLocalGenerator` and `cmQtAutoGenInitializer` to keep compile-time coupling lower.
- Requires standard containers for ownership, maps, and per-config caches.

## Integration Points
- Serves as the handoff object between higher-level CMake generation code and the per-target autogen subsystem.
- The keyword table is a shared contract consumed by `cmQtAutoGenInitializer` when interpreting target/source properties.
- The compiler-feature cache bridges configure-time tool probing with later runtime metadata generation.

## Risks
- Because `Keywords` is the canonical property-name source, accidental renames here would break all property lookups downstream.
- The `friend` relationship indicates cross-class coupling; interface changes can ripple into `cmQtAutoGenInitializer`.
- The class stores raw `cmLocalGenerator*` keys in maps, so its lifetime assumptions must continue to match the generator lifetime.

## Test/Build Signals
- The header shows the intended generation protocol clearly: construct once, initialize targets, then set them up.
- Presence of `CompilerFeatures_` and `GetCompilerFeatures(...)` signals that tool behavior is not hardcoded and must be validated during generation.
