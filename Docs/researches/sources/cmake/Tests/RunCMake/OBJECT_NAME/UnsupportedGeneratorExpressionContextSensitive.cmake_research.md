# Research: sources/cmake/Tests/RunCMake/OBJECT_NAME/UnsupportedGeneratorExpressionContextSensitive.cmake

## Purpose
This file defines the `UnsupportedGeneratorExpressionContextSensitive` CMake test case in the `OBJECT_NAME` suite. It configures a minimal project or target graph intended to exercise unsupported generator expression context sensitive, usually by emitting generator state that sibling check or output fixtures validate. The case body is 2 lines.

## Important APIs/Data Structures
- Dominant CMake commands: `add_library`, `set_property`.
- Declared build objects: targets `objlib`.

## Control Flow
The case configures its behavior through the top-level sequence `add_library` -> `set_property`. When the harness loads this file, those commands materialize a tiny target graph, file-generation rule, or property assignment whose generated build files become the real subject of the test.

## Dependencies
- Local file references in the same test directory: `sources/cmake/Tests/RunCMake/OBJECT_NAME/lib.c`.
- Nearest harness file: `sources/cmake/Tests/RunCMake/OBJECT_NAME/RunCMakeTest.cmake`.

## Integration Points
- It plugs into `sources/cmake/Tests/RunCMake/OBJECT_NAME/RunCMakeTest.cmake`, which is the nearest suite driver or project entry point.
- Related same-directory fixtures/cases: `sources/cmake/Tests/RunCMake/OBJECT_NAME/UnsupportedGeneratorExpressionContextSensitive-result.txt`, `sources/cmake/Tests/RunCMake/OBJECT_NAME/UnsupportedGeneratorExpressionContextSensitive-stderr.txt`.
- The script itself reaches into sibling artifacts such as `sources/cmake/Tests/RunCMake/OBJECT_NAME/lib.c`.

## Risks
- Because the case is intentionally minimal, it may only cover the narrow path encoded here. Related behaviors can regress elsewhere if they do not produce the same generated-file shape or target graph.
- Configuration-dependent generator expressions make the case especially sensitive to single-config versus multi-config semantics and file naming.

## Test/Build Signals
- Nearest harness: `sources/cmake/Tests/RunCMake/OBJECT_NAME/RunCMakeTest.cmake`.
- Configured targets: `objlib`.
- Paired artifacts available in the same directory: `sources/cmake/Tests/RunCMake/OBJECT_NAME/UnsupportedGeneratorExpressionContextSensitive-result.txt`, `sources/cmake/Tests/RunCMake/OBJECT_NAME/UnsupportedGeneratorExpressionContextSensitive-stderr.txt`.
