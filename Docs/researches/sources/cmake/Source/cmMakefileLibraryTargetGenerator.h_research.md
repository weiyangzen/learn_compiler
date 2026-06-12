# Research: sources/cmake/Source/cmMakefileLibraryTargetGenerator.h

## Purpose
Declares the library-target specialization for the Unix Makefile backend. The class extends the common makefile target generator with library-specific rule writers and small pieces of state used during linking.

## Important APIs/data structures
- Class: `cmMakefileLibraryTargetGenerator : public cmMakefileTargetGenerator`.
- Public API: constructor, virtual destructor, and `WriteRuleFiles()`.
- Protected helpers split behavior by library form: `WriteObjectLibraryRules`, `WriteStaticLibraryRules`, `WriteSharedLibraryRules`, `WriteModuleLibraryRules`, `WriteFrameworkRules`, `WriteDeviceLibraryRules`, `WriteNvidiaDeviceLibraryRules`, `WriteLibraryRules`.
- Stored state: `FrameworkVersion` and private `DeviceLinkObject`.

## Control flow
- The header presents a layered design:
  `WriteRuleFiles` chooses the library mode,
  per-mode helpers prepare flags or special cases,
  `WriteLibraryRules` handles the shared linking/archive path,
  CUDA-specific helpers inject device-link steps ahead of final outputs.

## Dependencies
- Inherits all common rule-generation machinery from `cmMakefileTargetGenerator`.
- Forward-declares `cmGeneratorTarget`; actual implementation also depends on local/global generators, link-line computers, and bundle helpers.

## Integration points
- Meant to be instantiated by the factory in the base class for `STATIC_LIBRARY`, `SHARED_LIBRARY`, `MODULE_LIBRARY`, and `OBJECT_LIBRARY` target types.
- The protected API surface indicates that subclasses are not expected; instead, the class is itself the concrete library backend.

## Risks
- The header exposes many narrowly specialized helpers, which signals high coupling to platform and target-type policy.
- `DeviceLinkObject` is cross-method state; incorrect lifetime assumptions in implementation can affect final link inputs.

## Test/build signals
- Any implementation change should preserve the class contract expected by the factory and by `WriteRuleFiles`.
- Compilation signals include successful override matching for `WriteRuleFiles` and consistent ownership/destruction through the base class.
