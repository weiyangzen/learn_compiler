# Research: sources/cmake/Modules/UseSWIG.cmake

## Purpose
Implements CMake’s SWIG integration layer by turning `.i` interface files into generated wrapper sources, support files, and library targets across multiple target languages, while preserving several legacy behaviors behind policy gates.

## Important APIs/Data Structures
- Policies: `CMP0116` for depfile normalization, plus runtime checks for `CMP0078`, `CMP0086`, and `CMP0122`.
- Core helpers: `__SWIG_COMPUTE_TIMESTAMP`, `SWIG_MODULE_INITIALIZE`, `SWIG_GET_EXTRA_OUTPUT_FILES`, `SWIG_ADD_SOURCE_TO_MODULE`.
- Public APIs: deprecated `SWIG_ADD_MODULE`, main `SWIG_ADD_LIBRARY`, deprecated/compat `SWIG_LINK_LIBRARIES`.
- Key variables/properties:
  `UseSWIG_MODULE_VERSION`,
  `UseSWIG_TARGET_NAME_PREFERENCE`,
  `SWIG_SOURCE_FILE_EXTENSIONS`,
  `SWIG_USE_SWIG_DEPENDENCIES`,
  `SWIG_MODULE_<name>_*`,
  target properties `SWIG_SUPPORT_FILES`, `SWIG_SUPPORT_FILES_DIRECTORY`,
  source properties like `CPLUSPLUS`, `OUTPUT_DIR`, `OUTFILE_DIR`, `USE_SWIG_DEPENDENCIES`, `SWIG_MODULE_NAME`.
- Helper script path: `UseSWIG/ManageSupportFiles.cmake`.

## Control Flow
- The module initializes language-specific extra file extensions and support-file management script paths.
- `SWIG_MODULE_INITIALIZE` canonicalizes language names, infers `-noproxy`, validates the language, and adds Perl `-shadow` behavior.
- `SWIG_GET_EXTRA_OUTPUT_FILES` infers the module basename from a source property, `%module` directive, or file basename, then predicts generated support files per language.
- `SWIG_ADD_SOURCE_TO_MODULE` resolves per-source output directories, decides whether generator-supported implicit dependencies should be used, assembles SWIG flags from source properties, target properties, and legacy variables, computes generated wrapper filenames, and emits an `add_custom_command` invoking the SWIG executable.
- For `UseSWIG_MODULE_VERSION > 1`, it stages support files through a working directory and calls `ManageSupportFiles.cmake` to clean/copy them.
- For Makefile generators without SWIG depfiles, it uses a timestamp/byproducts workaround so removed dependencies are noticed.
- `SWIG_ADD_LIBRARY` parses arguments, validates policy-driven target naming, filters SWIG interface files from ordinary sources, calls `SWIG_ADD_SOURCE_TO_MODULE` for each interface, creates the library target, applies language-specific naming rules (Python prefix, Java `.jnilib`, Ruby `.bundle`, Windows `.pyd`, etc.), and exports legacy variables for compatibility.
- `SWIG_LINK_LIBRARIES` dispatches either to `target_link_libraries` on the standard target or to the legacy real target name.

## Dependencies
- Requires `FindSWIG`-provided `SWIG_EXECUTABLE` and `SWIG_DIR`.
- Uses generator expressions heavily for source and target property propagation.
- Calls `UseSWIG/ManageSupportFiles.cmake` as a helper script.
- Behavior depends on generator family: Make, Ninja, Xcode, and Visual Studio support optional SWIG depfiles.

## Integration Points
- Projects create wrapper libraries with `swig_add_library` and can then use normal target commands like `target_link_libraries`.
- Generated source files inherit include directories, compile definitions, and compile options from both source and target properties.
- Output target properties expose support-file locations for install or packaging logic.
- Multiple policy checks preserve compatibility with older target names and module-name passing semantics.

## Risks
- The module is one of the more stateful CMake compatibility layers: behavior depends on policies, generators, target properties, source properties, and legacy globals simultaneously.
- Multi-config generators are explicitly unsupported for configuration-specific SWIG outputs.
- Shared output directories are dangerous with `UseSWIG_MODULE_VERSION=2` because cleanup removes existing support files before regeneration.
- Depfile handling and timestamp workarounds differ by generator, so incremental rebuild behavior can vary.
- Language-specific output naming logic is dense and easy to regress.

## Test/Build Signals
- Misconfiguration produces `FATAL_ERROR`s for missing `LANGUAGE`, missing `SOURCES`, invalid module version/name preference, unsupported compiler policies, or no SWIG interface files.
- Successful configuration yields wrapper sources marked `GENERATED`, optional `<name>_swig_compilation` timestamp targets, and populated `SWIG_SUPPORT_FILES*` target properties.
- Build logs show `Swig compile <infile> for <language>`.
