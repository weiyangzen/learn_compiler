# Research: sources/cmake/Source/cmLocalCommonGenerator.cxx

## Purpose

This source file implements generator functionality shared by local Makefile-like backends, specifically common handling for configuration-name selection, Fortran module flags, target intermediate-directory naming, and object-file location computation.

## Important APIs and Data Structures

- `cmLocalCommonGenerator::cmLocalCommonGenerator(cmGlobalGenerator*, cmMakefile*)`
  - Initializes the base `cmLocalGenerator` and snapshots the applicable configuration names.
- `GetWorkingDirectory()`
  - Returns the current binary directory from `StateSnapshot`.
- `GetTargetFortranFlags(cmGeneratorTarget const*, std::string const&)`
  - Builds the flags string used for Fortran module output and module search paths.
- `ComputeLongTargetDirectory(cmGeneratorTarget const*)`
  - Encodes the conventional long-form intermediate directory name (`<target>.dir` or `<target>_dir` on VMS).
- `GetTargetDirectory(cmGeneratorTarget const*, cmStateEnums::IntermediateDirKind)`
  - Chooses between short and long target directory naming based on target settings.
- `ComputeObjectFilenames(std::map<cmSourceFile const*, cmObjectLocations>&, std::string const&, cmGeneratorTarget const*)`
  - Fills short, long, and install object locations for a target’s source-file mapping.

## Control Flow

1. The constructor inspects the global generator’s configuration model. For multi-config generators, it copies configuration names from the first makefile attached to the global generator; for single-config generators, it uses the current makefile’s per-directory generator configs.
2. `GetWorkingDirectory` is a simple accessor into the inherited `StateSnapshot`.
3. `GetTargetFortranFlags` builds up a flags string step by step:
  - appends the generic module-output flag
  - resolves the module directory from the target or a makefile default
  - emits the required module-directory flag
  - optionally emits an include flag for the same directory
  - if `CMAKE_Fortran_MODPATH_FLAG` is defined, enumerates include directories and duplicates them with that separate module-search flag
4. `ComputeLongTargetDirectory` and `GetTargetDirectory` map target metadata to the output subdirectory used for intermediate artifacts.
5. `ComputeObjectFilenames` iterates the source-to-object mapping, computes both short and long object paths via inherited helpers, tracks whether source extensions were kept, and updates install-object locations.

## Dependencies

- Inherits from `cmLocalGenerator` and therefore depends on its object-naming, flag-appending, include-directory, and path-conversion helpers.
- Uses `cmGeneratorTarget` for target-specific configuration such as module directory, object directory, custom object extension, and short-object-name preference.
- Uses `cmGlobalGenerator` and `cmMakefile` to determine configuration sets and generator variables.
- Uses `cmOutputConverter`, `cmStringAlgorithms`, and `cmValue` for output formatting and variable lookup.
- Uses `cmObjectLocation` and `cmSourceFile` through the object-location mapping interface.

## Integration Points

- `cmLocalCommonGenerator.h` declares this shared generator base used by concrete local generators, including `cmLocalFastbuildGenerator`.
- `cmLocalFastbuildGenerator.cxx` inherits `GetConfigNames`, `GetTargetFortranFlags`, and target-directory/object-location logic from this implementation, while overriding specific backend behavior where needed.
- The Fortran flags path integrates target metadata, makefile definitions, and output conversion into command-line fragments that backend-specific target generators will emit.

## Risks

- The constructor’s choice of configuration source is intentionally compatibility-driven. Changes here can alter per-directory config behavior for single-config generators or break assumptions about the first makefile in multi-config mode.
- Fortran flag generation depends on multiple optional definitions (`MODOUT_FLAG`, `MODDIR_FLAG`, `MODDIR_INCLUDE_FLAG`, `MODPATH_FLAG`); missing or inconsistent definitions can silently change generated compiler flags.
- Object-file location computation relies on inherited helper semantics, including short-name collision handling and custom extension rules, so behavior may be difficult to reason about from this file alone.

## Test and Build Signals

- Cross-generator tests involving multi-config versus single-config behavior are important signals because the constructor intentionally diverges between those cases.
- Fortran module-output tests are a direct runtime signal for `GetTargetFortranFlags`, especially when compilers require explicit include or module-path flags.
- Object-file path generation for install and intermediate outputs provides backend-level build signals when target object references or install rules are exercised.
