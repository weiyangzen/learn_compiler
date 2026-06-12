# Research: sources/cmake/Modules/UseSWIG/ManageSupportFiles.cmake

## Purpose
Supports `UseSWIG.cmake` by cleaning staged support-file directories before regeneration and copying staged files into the final SWIG output directory afterward.

## Important APIs/Data Structures
- Inputs: `ACTION`, `SUPPORT_FILES_WORKING_DIRECTORY`, `SUPPORT_FILES_OUTPUT_DIRECTORY`.
- `ACTION=CLEAN`: `file(GLOB_RECURSE ...)`, `file(REMOVE ...)`, `file(REMOVE_RECURSE ...)`, `file(MAKE_DIRECTORY ...)`.
- `ACTION=COPY`: `file(GLOB ...)`, `file(COPY ...)`.

## Control Flow
- For `CLEAN`, it collects all files/dirs relative to the working directory, removes matching paths from the output directory, deletes the working directory, and recreates it.
- For `COPY`, it copies current staged files from the working directory to the output directory.

## Dependencies
- Executed via `cmake -P` from `UseSWIG.cmake`.
- Assumes working/output directories were computed by the caller.

## Integration Points
- Central to `UseSWIG_MODULE_VERSION=2`, where support files are staged into a per-source working directory before being copied into the user-visible output directory.

## Risks
- Cleanup is broad: if the working/output directory pair is wrong, unrelated generated files may be deleted.
- It does not distinguish “principal” vs incidental support files; it mirrors filesystem state.

## Test/Build Signals
- Success is observed through emptied/recreated staging directories and copied support files in the final output directory.
