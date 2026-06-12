# Research: sources/cmake/Source/cmMakefileLibraryTargetGenerator.cxx

## Purpose
Implements the makefile-generator specialization for library targets. It turns a `cmGeneratorTarget` of type static, shared, module, or object library into `build.make` rules, link steps, clean rules, relink/preinstall rules, and Apple/CUDA-specific side outputs.

## Important APIs/data structures
- `cmMakefileLibraryTargetGenerator` derives from `cmMakefileTargetGenerator`.
- Key entry points: `WriteRuleFiles`, `WriteStaticLibraryRules`, `WriteSharedLibraryRules`, `WriteModuleLibraryRules`, `WriteObjectLibraryRules`, `WriteLibraryRules`.
- State carried in this file: `FrameworkVersion` and `DeviceLinkObject`.
- Uses `cmGeneratorTarget::Names` from the base class to resolve output, real-name, soname, import-library, and PDB naming.

## Control flow
- `WriteRuleFiles` creates the rule file, emits common/object/dependency scaffolding from the base class, then dispatches by target type.
- Shared and module libraries may emit both normal link rules and relink rules when `NeedRelinkBeforeInstall` is true.
- CUDA-capable library flows may emit a separate device-link object before main library linking.
- `WriteLibraryRules` is the central path: collect dependencies, compute flags, choose output directories, create link/archive commands, optionally wrap them in link scripts, add symlink/text-stub rules, then register clean and driver rules.

## Dependencies
- Relies heavily on base-class services such as `AppendLinkDepends`, `CreateObjectLists`, `CreateLinkLibs`, `CreateLinkScript`, `WriteMakeRule`, and `WriteTargetDriverRule`.
- Uses `cmLocalGenerator`, `cmGlobalUnixMakefileGenerator3`, `cmLinkLineComputer`, `cmLinkLineDeviceComputer`, and `cmRulePlaceholderExpander`.
- Apple-specific behavior depends on `cmOSXBundleGenerator`; CUDA-specific behavior depends on CMake CUDA definitions and device-link helpers.

## Integration points
- Chosen by `cmMakefileTargetGenerator::New` for library-like target kinds.
- Consumes target metadata from `cmGeneratorTarget`: linker language, names, bundle/framework mode, import library behavior, AIX/Apple/CUDA properties, build events, and linker tool.
- Produces the per-target rules later consumed by Unix Makefile generators and CMake dependency scanning.

## Risks
- The file has several platform branches; naming, symlink, or import-library regressions can be platform-specific and easy to miss.
- `WriteLibraryRules` is dense and stateful; changes around response files, archive rules, or `DeviceLinkObject` can affect long command lines or CUDA builds.
- Relink handling duplicates much of normal link behavior, so fixes may need to be applied in both paths.

## Test/build signals
- Strong signals are successful generation of `build.make`, `DependInfo.cmake`, link scripts, symlink rules, and optional Apple text stubs.
- Build coverage should include static/shared/module/object libraries, CUDA separable compilation, Apple framework/CFBundle outputs, import libraries, and preinstall relink scenarios.
