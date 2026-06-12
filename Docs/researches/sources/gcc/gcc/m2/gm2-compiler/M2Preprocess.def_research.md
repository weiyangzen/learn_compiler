# Research: sources/gcc/gcc/m2/gm2-compiler/M2Preprocess.def

## Purpose
`M2Preprocess` wraps invocation of the C preprocessor for Modula-2 sources and manages the temporary files produced by that step. It isolates the driver from filename and cleanup policy details.

## Important APIs/data structures
The primary API is `PreprocessModule(filename, topSource, deleteDep, outputDep): String`, which returns either the original file or a generated preprocessed file. `MakeSaveTempsFileNameExt` computes output names for saved temporaries, and `OnExitDelete` registers cleanup work. The only exposed data structure is `DynamicStrings.String`.

## Control flow
The normal sequence is: decide whether preprocessing is enabled, call `PreprocessModule`, compile the returned path, and rely on `OnExitDelete` for cleanup unless save-temps policy retains the file. `MakeSaveTempsFileNameExt` supports the branch where the compiler must materialize stable filenames rather than anonymous temporaries.

## Dependencies
The interface depends on `DynamicStrings.String`. The comments show hidden dependencies on `M2Options`-style save-temps and dependency-generation settings, current working directory policy, and process-exit cleanup.

## Integration points
This module sits between the command-line/driver layer and the parser. It also touches dependency output generation via `outputDep`, so it connects preprocessing with makefile dependency modes.

## Risks
Filename policy is subtle here: top-level source handling, dependency side effects, save-temps directories, and cleanup registration all need to stay consistent. Incorrect use can leak temporary files or compile the wrong path.

## Test/build signals
The interface exposes the main operational branches directly: preprocess or passthrough, save-temps naming, and deferred deletion. Good signals include stable temporary naming, correct dependency file treatment, and deterministic cleanup when the compiler exits.
