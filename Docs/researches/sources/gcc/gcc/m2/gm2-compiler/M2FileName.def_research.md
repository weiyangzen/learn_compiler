# Research: sources/gcc/gcc/m2/gm2-compiler/M2FileName.def

## Purpose
This module centralizes filename and module-name transformations needed by gm2.

## Important APIs/Data Structures
It exports `CalculateFileName`, `CalculateStemName`, `ExtractExtension`, and `ExtractModule`, all operating on `DynamicStrings.String`. The comments emphasize OS- and compiler-specific filename-length handling and safe concatenation/ownership behavior for extensions.

## Control Flow
Callers use `CalculateFileName` and `CalculateStemName` when deriving output or related filenames from module names, and use `ExtractExtension` or `ExtractModule` when moving in the opposite direction from path text back to module-oriented naming.

## Dependencies
Its only explicit dependency is `DynamicStrings.String`.

## Integration Points
This module connects module scheduling, source lookup, and output naming. It is a natural dependency for driver code, batch compilation queues, and dump/output-file generation.

## Risks
Filename normalization is platform-sensitive. The comments signal hidden truncation or length rules, so changing implementation behavior could break compatibility with existing naming conventions or generated artifacts.

## Test/Build Signals
Important signals are deterministic filename generation across platforms and correct stripping or preservation of extensions. Build regressions are low risk, but naming regressions would surface in file discovery or output placement tests.
