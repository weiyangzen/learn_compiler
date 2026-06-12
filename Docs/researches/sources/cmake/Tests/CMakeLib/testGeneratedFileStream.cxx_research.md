# Research: sources/cmake/Tests/CMakeLib/testGeneratedFileStream.cxx

## Purpose
Checks that `cmGeneratedFileStream` writes final files successfully and cleans up temporary `.tmp` files.

## Important APIs/Data Structures
- `cmGeneratedFileStream`.
- `cmSystemTools::FileExists` and `cmSystemTools::RemoveFile`.
- Local `cmFailed` macro.

## Control Flow
- Opens and writes four generated files in sequence.
- Verifies each final file exists and each temporary companion file does not.
- Prints a success message or a targeted failure message.
- Removes the generated files before returning.

## Dependencies
- Includes `cmGeneratedFileStream.h`, `cmSystemTools.h`, and standard IO/string headers.

## Integration Points
- Protects the atomic/generated-file writing utility used wherever CMake emits files through a temp-then-rename workflow.

## Risks
- The nested existence checks are verbose and can obscure which earlier action failed.
- Cleanup only removes final files; if temp-file handling regresses badly, artifacts could remain in the working directory.

## Test/Build Signals
- Aggregated under `CMakeLibTests`.
- Verifies both positive output creation and negative absence of temp files.
