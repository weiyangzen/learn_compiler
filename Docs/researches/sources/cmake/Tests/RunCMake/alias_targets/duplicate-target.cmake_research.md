# Research: sources/cmake/Tests/RunCMake/alias_targets/duplicate-target.cmake

## Purpose

This CMake script defines a test scenario within the `alias_targets` `RunCMake` suite. It encodes one focused configuration, policy, or generator behavior so the harness can verify CMake's handling of that case using a small, isolated project description.

## Important APIs and Data Structures

Primary CMake commands/macros used here are `add_library`. Named targets or case identifiers exposed by the file include `foo1`, `foo2`, `imp1`, `imp2`, `alias1`, `alias2`.

## Control Flow

When CMake configures the directory, the resulting target graph or generated metadata becomes the observable output consumed by companion `-check.cmake` or `-stdout/-stderr/-result` files.

## Dependencies

The file is also coupled to sibling fixtures in `sources/cmake/Tests/RunCMake/alias_targets`, notably `duplicate-target-CMP0107-NEW-result.txt`, `duplicate-target-CMP0107-NEW-stderr.txt`, `duplicate-target-CMP0107-NEW.cmake`, `duplicate-target-CMP0107-OLD-stderr.txt`, `duplicate-target-CMP0107-OLD.cmake`.

## Integration Points

The file integrates into the CMake `alias_targets` `RunCMake` regression suite rather than standing alone. It contributes one scenario node in the suite: the driver configures it, optional build steps execute it, and a companion output or check file validates the result. Related listed files in the same directory include `duplicate-target-CMP0107-NEW-result.txt`, `duplicate-target-CMP0107-NEW-stderr.txt`, `duplicate-target-CMP0107-NEW.cmake`, `duplicate-target-CMP0107-OLD-stderr.txt`, `duplicate-target-CMP0107-OLD.cmake`, which form the immediate local context for this integration.

## Risks

These tests are sensitive to generator-specific behavior, so seemingly small changes in emitted paths, project structure, policy defaults, or diagnostic wording can invalidate them. The directory-level coupling is high: renaming, moving, or changing nearby paired files without updating the harness will usually break the case.

## Test and Build Signals

Build and test signals are indirect: successful configure/generate, optional successful build or install, and successful comparison against companion `-check.cmake` or `-stdout/-stderr/-result` fixtures. Companion verification artifacts in the same directory include `duplicate-target-CMP0107-NEW-result.txt`, `duplicate-target-CMP0107-NEW-stderr.txt`, `duplicate-target-CMP0107-NEW.cmake`, `duplicate-target-CMP0107-OLD-stderr.txt`.
