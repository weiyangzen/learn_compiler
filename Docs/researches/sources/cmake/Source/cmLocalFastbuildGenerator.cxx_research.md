# Research: sources/cmake/Source/cmLocalFastbuildGenerator.cxx

## Purpose

This source file implements the FASTBuild-specific local generator. It drives per-target FASTBuild emission, customizes object-file naming to match FASTBuild’s artifact conventions, adapts shell escaping and include-path formatting for the backend, and collects directory-level clean files.

## Important APIs and Data Structures

- `cmLocalFastbuildGenerator::cmLocalFastbuildGenerator(cmGlobalGenerator*, cmMakefile*)`
  - Constructs the FASTBuild local generator on top of `cmLocalCommonGenerator`.
- `Generate()`
  - Main backend-generation loop for all generator targets and configurations in the directory.
- `GetGlobalFastbuildGenerator()` const/non-const
  - Typed accessors that cast the base `cmGlobalGenerator` to `cmGlobalFastbuildGenerator`.
- `ComputeObjectFilenames(...)` override
  - FASTBuild-specific object-path handling, particularly around custom extensions.
- `AppendFlagEscape(...)` override
  - Escapes flags for FASTBuild shell/command consumption.
- `AdditionalCleanFiles(std::string const&)`
  - Evaluates the `ADDITIONAL_CLEAN_FILES` directory property and registers resolved paths for cleanup.
- `ConvertToIncludeReference(...)` override
  - Converts include paths and optionally relativizes them against the top-level binary directory when the global generator uses relative paths.
- `MaybeRelativeToWorkDir(...)` override
  - Reuses `MaybeRelativeToTopBinDir`, making FASTBuild path relativity top-binary-dir oriented instead of current-working-dir oriented.

## Control Flow

1. `Generate()` obtains the directory’s generator targets and skips any target not participating in the build system.
2. For each in-build target and each configuration from `GetConfigNames()`, it allocates a `cmFastbuildTargetGenerator` via `New(target.get(), config)`.
3. If target-generator creation succeeds, it calls `Generate()` on that object and then deletes it manually.
4. After each target/config iteration, it calls `AdditionalCleanFiles(config)` to register directory-level cleanup artifacts for that configuration.
5. `ComputeObjectFilenames` computes the long object location for each source file using inherited helper logic, fills install-object locations, and then patches the path when a custom object extension is present because FASTBuild appends the custom extension rather than replacing the source suffix.
6. `AppendFlagEscape` runs the inherited shell-escape logic and then appends the escaped flag. The comment notes FASTBuild’s special dollar escaping model, though the replacement line is currently disabled.
7. `AdditionalCleanFiles` reads the `ADDITIONAL_CLEAN_FILES` property, evaluates generator expressions for the current config, expands the result as a `cmList`, resolves relative paths against the current binary directory, converts each to FASTBuild path syntax, and registers it with the global generator.
8. `ConvertToIncludeReference` first performs normal output conversion for an existing path. If FASTBuild is using relative paths and the input is absolute, it computes a relative path from the top-level binary directory, with a special `"."` case when the include reference equals that directory.

## Dependencies

- Inherits core local-generator behavior from `cmLocalCommonGenerator`.
- Uses `cmFastbuildTargetGenerator` to emit per-target backend content.
- Uses `cmGlobalFastbuildGenerator` for typed global-generator access and cleanup/path-registration helpers.
- Uses `cmGeneratorExpression` to evaluate directory properties that may contain config-dependent expressions.
- Uses `cmList` to expand `ADDITIONAL_CLEAN_FILES`.
- Uses `cmSystemTools`, `cmStringAlgorithms`, `cmValue`, and `cmake` utility accessors for path normalization and generator-state queries.

## Integration Points

- Declared in `cmLocalFastbuildGenerator.h`.
- Cooperates with `cmLocalCommonGenerator` for shared config, path, and object-location behavior while overriding FASTBuild-specific differences.
- Feeds work into `cmFastbuildTargetGenerator` and `cmGlobalFastbuildGenerator`, so it acts as the local-directory orchestrator in the FASTBuild backend stack.
- Its custom object-location logic exists specifically to keep `$<TARGET_OBJECTS>` resolution consistent with FASTBuild’s naming convention.

## Risks

- `Generate()` manually manages `cmFastbuildTargetGenerator` lifetime with raw pointers and `delete`, so early-return or exception behavior would need care if this code evolves.
- `AdditionalCleanFiles` is called inside the target/config loop, even though it is directory-level work. If the same clean file appears across multiple targets in one config, duplicate registration depends on global-generator deduplication outside this file.
- FASTBuild’s custom-extension behavior intentionally differs from normal object-file naming. Reusing shared helper logic without this patch would break generated object references, especially for CUDA/PTX flows.
- Relative include-path conversion depends on global `UsingRelativePaths` and top-level binary directory semantics; path bugs here would be backend-specific and hard to notice outside relative-path builds.

## Test and Build Signals

- The inline comment references the `CudaOnly.ExportPTX` test as the motivating signal for the custom-extension path behavior, making CUDA object-export cases an especially relevant regression test.
- FASTBuild backend generation across multiple configurations is a runtime signal for the nested target/config loop in `Generate()`.
- Cleanup-file registration and relative include-path handling are best validated by backend-specific integration tests that inspect emitted FASTBuild files or cleanup behavior.
