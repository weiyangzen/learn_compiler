# Research: sources/cmake/Source/cmExportBuildAndroidMKGenerator.cxx

## Purpose
Implements build-tree Android NDK export generation for the `export(TARGETS ... ANDROID_MK ...)` path.

## Important APIs/data structures
- `GenerateMainFile()` drives export collection and per-target emission.
- `GenerateImportHeaderCode()` writes `LOCAL_PATH := $(call my-dir)`.
- `GenerateImportTargetCode()` writes `LOCAL_MODULE` and `LOCAL_SRC_FILES` for one target.

## Control flow
- Collects exported targets through `CollectExports`, aborting on duplicates.
- For each exported target, emits basic target records, appends build-interface includes, gathers interface properties, resolves interface link libraries in build context, and writes Android.mk property blocks.
- Uses `target->GetFullPath(noConfig)` for `LOCAL_SRC_FILES`, with an in-code `FIXME` noting the missing configuration choice.

## Dependencies
- Depends on `cmExportBuildFileGenerator` for export discovery and build-tree property population.
- Uses `cmGeneratorExpression`, `cmGeneratorTarget`, `cmSystemTools`, and `cmTarget`.

## Integration points
- Concrete subclass of both `cmExportBuildFileGenerator` and `cmExportAndroidMKGenerator`.
- Selected by `cmExportCommand` when `export(TARGETS ...)` uses the `ANDROID_MK` option.

## Risks
- The `noConfig` path selection is a visible limitation for multi-config generators.
- Android.mk output only reflects target types that the base Android exporter knows how to translate.

## Test/build signals
- The implementation is straightforward text generation, so snapshot tests are a good fit.
- The explicit `FIXME` around configuration handling is a strong sign that multi-config behavior deserves regression coverage.
