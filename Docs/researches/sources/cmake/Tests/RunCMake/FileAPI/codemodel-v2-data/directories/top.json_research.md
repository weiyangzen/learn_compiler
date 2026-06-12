# Research: sources/cmake/Tests/RunCMake/FileAPI/codemodel-v2-data/directories/top.json

## Purpose
This fixture describes the top-level codemodel directory node for project `codemodel-v2`. It anchors child directory discovery, exposes concrete and abstract target membership, and records install-rule expectations through `13` installer entries.

## Important APIs/Data Structures
Top-level directory keys include `source`, `build`, `childSources`, `targetIds`, `abstractTargetIds`, `minimumCMakeVersion`, `hasInstallRule`, and `installers`. The installer objects carry `component`, `type`, `destination`, `paths`, optional `pathsNamelink`, target linkage fields such as `targetId` and `targetIndex`, and nested `backtrace` frames.

## Control Flow
Control flow is declarative: the codemodel root points at child directories, then enumerates target ids, then finishes with installer objects that replay how `install(...)` calls were lowered into destination-specific records. Each installer backtrace lets the test walk from the JSON leaf back to the originating CMake command.

## Dependencies
The directory node depends on the rest of the codemodel response for resolution: it references 10 concrete target ids and 1 abstract target ids, and its `installers` refer back to target records through `targetId` and `targetIndex`. The backtrace stacks reference `codemodel-v2.cmake` and the top-level `CMakeLists.txt`, so the fixture also depends on those command sites staying stable.

## Integration Points
This file integrates the directory layer with both the project layer and the target/install layers. Consumers can use `childSources` to join into other directory records, `targetIds` to fetch target objects, and `installers` to compare install metadata against target artifact patterns and install destinations.

## Risks
The main risk is overfitting to regex-shaped expectations that encode generator, platform, and version-specific install naming rules. The `_dllExtra`, `pathsNamelink`, and `targetInstallNamelink` branches show that consumers must tolerate platform-dependent record expansion without losing the backtrace link to the original install command.

## Test/Build Signals
Build and test signal comes from the fact that this root directory fixture references install commands in ^CMakeLists\.txt$, ^codemodel-v2\.cmake$ and sets `minimumCMakeVersion` to `3.13` with `hasInstallRule` enabled. A failing File API test here would usually mean the codemodel emitter changed how it reports directory roots or install rules.
