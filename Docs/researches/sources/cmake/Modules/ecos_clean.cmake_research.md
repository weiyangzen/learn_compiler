# Research: sources/cmake/Modules/ecos_clean.cmake

## Purpose
Performs aggressive cleanup of generated eCos subdirectories under a specified `ECOS_DIR`.

## Important APIs/Data Structures
- `file(GLOB _files ${ECOS_DIR}/*)`.
- Iterates entries and removes directories whose base name matches `^[a-z]+$`.

## Control Flow
- Globs direct children of `ECOS_DIR`.
- For each directory child, computes the basename.
- Removes the directory recursively if the basename contains only lowercase letters.

## Dependencies
- Invoked by `UseEcos.cmake` through the `ecosclean` target.

## Integration Points
- Intended to clear generated eCos working directories while avoiding names like `CVS` or dot-directories.

## Risks
- The name-based heuristic is broad and filesystem-driven; any lowercase-only directory under `ECOS_DIR` is eligible for deletion.
- Quoting is minimal, so unusual path contents may be brittle.

## Test/Build Signals
- Success is visible only through removed directories; there is no explicit logging.
