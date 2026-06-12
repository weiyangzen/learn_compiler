# Research: sources/cmake/Utilities/ClangTidyModule/UsePragmaOnceCheck.h

## Purpose
- This header defines declarations or compile-time contracts used by the local test or utility scenario in `sources/cmake/Utilities/ClangTidyModule/UsePragmaOnceCheck.h`.

## Important APIs/Data Structures
- Named types and scopes declared here include `clang`, `tidy`, `cmake`, `UsePragmaOnceCheck`.
- Callable surface visible from the header includes `UsePragmaOnceCheck()`.
- Header-guard strategy is part of the API contract because duplicate inclusion behavior is explicitly controlled here.

## Control Flow
- The header does not execute by itself; it shapes downstream control flow by declaring functions, classes, constants, or macros that implementation files consume.

## Dependencies
- Direct header dependencies include `clang-tidy/ClangTidyCheck.h`, `clang-tidy/utils/FileExtensionsUtils.h`, `clang-tidy/FileExtensionsSet.h`.

## Integration Points
- Integration happens through inclusion by sibling source files and by framework-generated code where the declaration pattern matches platform conventions.

## Risks
- Header changes can ripple widely through dependent translation units, especially when declarations encode platform-specific types or ABI assumptions.

## Test/Build Signals
- Compiler diagnostics and any tests that include the header are the main signals that the contract still matches its implementations.
