# Research: sources/cmake/Modules/UseJava/ClearClassFiles.cmake

## Purpose
Deletes previously generated Java class files recorded in `java_class_filelist` before recompilation, preventing stale or duplicate `.class` files from polluting jars.

## Important APIs/Data Structures
- Uses policy `CMP0159 NEW` for `file(STRINGS ...)`.
- Reads `${CMAKE_JAVA_CLASS_OUTPUT_PATH}/java_class_filelist`.
- `list(TRANSFORM ... PREPEND ...)` reconstructs absolute paths before `file(REMOVE ...)`.

## Control Flow
- Validates `CMAKE_JAVA_CLASS_OUTPUT_PATH`.
- If the file list exists, reads entries, prepends the class-output root, removes the files, and logs a verbose cleanup message.
- Missing output-path configuration is a `FATAL_ERROR`.

## Dependencies
- Run as a `cmake -P` helper from `UseJava.cmake`.
- Depends on a previously generated `java_class_filelist`.

## Integration Points
- Sits immediately before `javac` in the `add_jar` build pipeline.

## Risks
- Cleanup scope is entirely driven by the file list; a stale or incomplete list leaves artifacts behind, while a corrupted list could remove unexpected files under the class directory.

## Test/Build Signals
- Emits `Clean class files from previous build` at verbose log level when removals occur.
- A successful rerun leaves the class directory ready for fresh compilation.
