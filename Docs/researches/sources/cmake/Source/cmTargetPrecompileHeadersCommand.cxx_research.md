# Research: sources/cmake/Source/cmTargetPrecompileHeadersCommand.cxx

## Purpose
Implements `target_precompile_headers(...)`, including path normalization for header tokens and the `REUSE_FROM` form.

## Important APIs/Data Structures
The file defines helper `ConvertToAbsoluteContent`, which preserves angle-bracket includes, quoted includes, absolute paths, and leading generator expressions while resolving other paths relative to the current source directory. `TargetPrecompileHeadersImpl` subclasses `cmTargetPropCommandBase`.

## Control Flow
The command delegates to the base with `PROCESS_REUSE_FROM`. When scope blocks contain explicit headers, direct content is normalized to absolute-ish form and appended to `PRECOMPILE_HEADERS`; interface content is normalized similarly and written to `INTERFACE_PRECOMPILE_HEADERS` through the inherited interface path. If `REUSE_FROM` is used, the base class sets `PRECOMPILE_HEADERS_REUSE_FROM` on the target instead of processing scoped content.

## Dependencies
Depends on `cmGeneratorExpression`, `cmSystemTools`, `cmTarget`, `cmList`, `cmListFileCache`, and the shared parser base.

## Integration Points
Mutates target precompile-header properties that later drive generator support for PCH reuse or direct header aggregation.

## Risks
The path-conversion rules deliberately treat include-style tokens differently from source paths. Regressions here could incorrectly absolutize `<header>` or `"header"` forms, breaking compiler command lines. `REUSE_FROM` validation is mostly delegated to the base and later consumers.

## Test/Build Signals
Tests should cover `REUSE_FROM`, relative header path expansion, preservation of angle/quoted forms, and interface propagation.
