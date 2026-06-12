# Research: sources/cmake/Tests/RunCMake/WorkingDirectory/buildAndTestNoBuildDir-stdout.txt

## Purpose
Expected textual output fixture for one WorkingDirectory harness case. The RunCMake/RunCTest framework compares actual result, stdout, or stderr against this checked-in payload.

## Important APIs/Data Structures
Plain-text fixture; its effective API is the filename convention that binds it to a named case and output stream.

## Control Flow
No executable control flow. The harness selects it after running the associated test and performs a content comparison.

## Dependencies
Depends on the matching scenario file and on stable CTest output wording.

## Integration Points
Connected to the case encoded in the filename, such as `dirNotExist` or `buildAndTestNoBuildDir`.

## Risks
Like most stderr/stdout fixtures, it is brittle against wording or path-format changes. The file currently records 1 line(s).

## Test/Build Signals
Its existence means the case has a pinned expectation for this channel. The current payload captures: `Failed to change working directory to ".*[/\\]buildAndTestNoBuildDir[/\\]CMakeLists\.txt": (Not a directory|Invalid argu`
