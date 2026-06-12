# Research: sources/cmake/Source/CPack/cmCPackDebGenerator.h

## Purpose
This header declares the Debian-specific CPack generator and defines the extension points it adds on top of the generic packaging pipeline.

## Important APIs/Data Structures
- `cmCPackDebGenerator` derives from `cmCPackGenerator`.
- Public construction is minimal: constructor, destructor, and `cmCPackTypeMacro` factory/type hooks.
- `CanGenerate()` is platform-sensitive. On macOS it probes for `dpkg`; elsewhere it preserves legacy always-available behavior.
- Protected overrides define the Debian lifecycle: `InitializeInternal`, `PackageFiles`, component packaging helpers, `.deb` extension selection, and component suffix mapping.
- Private helpers `createDebPackages`, `createDeb`, and `createDbgsymDDeb` split orchestration from actual package emission.
- `packageFiles` caches the staged file list handed to the low-level archive builder logic in the `.cxx`.

## Control Flow
- The class contract shows three packaging modes: per-pack via `PackageOnePack`, grouped/per-component via `PackageComponents`, and monolithic via `PackageComponentsAllInOne`.
- `PackageFiles()` is the main override the base class calls after staging is complete.
- `SupportsComponentInstallation()` is explicitly overridden, so Debian component behavior is opt-in rather than inherited blindly from the base class.

## Dependencies
- Inherits all option, staging, and logging machinery from `cmCPackGenerator`.
- Uses `cmSystemTools::FindProgram` inside `CanGenerate()`, making runtime tool discovery part of generator activation.
- Relies on standard containers for per-package file tracking and helper parameters.

## Integration Points
- Intended to be instantiated through `cmCPackGeneratorFactory` using the `cmCPackTypeMacro` factory hook.
- Participates in the base class install flow by customizing component suffixes and output extension.
- Serves as the declaration boundary between generic CPack behavior and the Debian-specific archive builder implemented in the `.cxx`.

## Risks
- The header exposes several Debian-only helper phases, which signals high coupling to option-script output; callers must not assume the generic base defaults are sufficient.
- `CanGenerate()` differs by host platform, so availability can change without any project-side configuration change.
- The private `packageFiles` cache means implementation correctness depends on synchronized staging and file discovery before archive emission.

## Test/Build Signals
- Compile-time activation only needs this declaration plus the base generator headers.
- Runtime availability signal is `CanGenerate()`, especially the `dpkg` probe on Apple hosts.
- The override set is a strong build signal: if signatures in `cmCPackGenerator` change, this class will fail to compile rather than silently drift.
