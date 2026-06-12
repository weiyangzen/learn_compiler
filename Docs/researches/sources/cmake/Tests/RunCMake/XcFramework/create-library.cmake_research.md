# Research: sources/cmake/Tests/RunCMake/XcFramework/create-library.cmake

## Purpose
Minimal indirection layer that includes `create-library-common.cmake`. Wrapper platform files use it so they can override deployment-target variables first and then share one library recipe.

## Important APIs/Data Structures
Its only API call is `include(create-library-common.cmake)`; meaningful state is inherited from the including wrapper and the shared recipe.

## Control Flow
Single-include dispatch.

## Dependencies
Depends entirely on `create-library-common.cmake` and wrapper-provided platform context.

## Integration Points
Included by many platform-specific `create-library-*.cmake` files in this directory.

## Risks
Low local risk; indirection exists mainly to keep wrapper files tiny and consistent.

## Test/Build Signals
Its success is measured by the downstream common recipe producing the expected archive.
