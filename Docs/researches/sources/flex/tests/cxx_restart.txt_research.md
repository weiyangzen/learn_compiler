# Research: sources/flex/tests/cxx_restart.txt

## Purpose
This fixture supplies ordinary multiline content for the C++ restart smoke test. Its role is simply to ensure the scanner performs a real pass before `yyrestart(NULL)` is called.

## Important APIs / Data Structures
No APIs are present. The data is two identical mixed numeric/text lines.

## Control Flow
The paired scanner consumes the file completely, then the program invokes restart logic. The content is incidental beyond making the initial `yylex()` nonempty.

## Dependencies
The file is intended for `cxx_restart.ll`.

## Integration Points
It integrates as deterministic stdin for a test centered on post-EOF API behavior rather than on token semantics.

## Risks
Because the scanner ignores all characters, this fixture cannot reveal content-sensitive bugs. It only supports the existence of a prior scan.

## Test / Build Signals
Expected success is full consumption followed by a safe restart call and the final OK message from the executable.
