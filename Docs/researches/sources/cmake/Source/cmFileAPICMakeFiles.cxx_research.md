# Research: sources/cmake/Source/cmFileAPICMakeFiles.cxx

## Purpose
`cmFileAPICMakeFiles.cxx` implements the file-API dumper for the `cmakeFiles` object kind. It produces a JSON summary of the source/build roots, the list of CMake input files observed across all local generators, and the set of glob expressions tracked for regeneration decisions.

## Important APIs/data structures
- Free function `cmFileAPICMakeFilesDump(cmFileAPI&, unsigned int)`: external entry point used by `cmFileAPI`.
- Internal helper class `CMakeFiles` with methods:
  `Dump()`, `DumpPaths()`, `DumpInputs()`, `DumpInput(std::string const&)`, `DumpGlobsDependent()`, and `DumpGlobDependent(cmGlobCacheEntry const&)`.
- State captured by `CMakeFiles`:
  `FileAPI`, `Version`, `CMakeModules`, `TopSource`, `TopBuild`, and `OutOfSource`.
- `cmGlobCacheEntry` drives the `globsDependent` payload.

## Control flow
1. `cmFileAPICMakeFilesDump` creates a `CMakeFiles` helper and returns `Dump()`.
2. The constructor pulls source/build roots and the CMake modules directory from the associated `cmake` instance and filesystem helpers, then determines whether the build is out-of-source.
3. `Dump()` creates the root JSON object, always adding `paths` and `inputs`, and conditionally adding `globsDependent` if the array is non-empty.
4. `DumpInputs()` walks every `cmLocalGenerator` from the global generator, then every listfile recorded on each associated `cmMakefile`.
5. `DumpInput()` annotates each file with flags:
   `isCMake` for module-root files, `isExternal` for files outside source/build roots, and `isGenerated` for build-tree files in out-of-source builds; it also relativizes source-tree paths.
6. `DumpGlobsDependent()` iterates cached glob entries from the `cmake` instance and serializes each through `DumpGlobDependent()`.

## Dependencies
- File-API coordinator: `cmFileAPI`.
- Build-model access: `cmake`, `cmGlobalGenerator`, `cmLocalGenerator`, `cmMakefile`.
- Glob tracking: `cmGlobCacheEntry`.
- Path classification and relativization: `cmSystemTools`.
- JSON output via `Json::Value`.

## Integration points
- Called only through `cmFileAPI::BuildCMakeFiles`.
- Reflects generator-side bookkeeping (`GetListFiles()`, `GetGlobCacheEntries()`) into a stable external JSON schema for IDEs/tools.
- Uses `GetCMakeInstance()` from `cmFileAPI` as its sole route to broader CMake state.

## Risks
- The implementation does not appear to de-duplicate identical list files across local generators, so consumers may need to tolerate repeated `inputs`.
- `Version` is stored but currently unused, which is fine for a fixed schema version but could hide missing branching if future versions diverge.
- Path classification depends on `IsSubDirectory` and source/build root comparisons; symlinked or normalized-path edge cases may affect `isExternal` and `isGenerated`.

## Test/build signals
- There are no inline test references in this file, so validation is likely indirect through `cmFileAPI` object-kind tests and downstream `RunCMake/FileAPI` checks.
- The existence of explicit schema toggles like `isCMake`, `isExternal`, `isGenerated`, and `globsDependent` suggests these fields are externally consumed and therefore compatibility-sensitive.
