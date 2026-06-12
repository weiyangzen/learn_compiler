# Research: sources/cmake/Modules/readme.txt

## Purpose
Tiny contributor-facing pointer file directing readers to the CMake developer manual and the module maintainer guidance wiki.

## Important APIs/Data Structures
- No executable APIs.
- References `cmake-developer(7)` and the Kitware community wiki URL for module maintainers.

## Control Flow
- None; this is plain text documentation.

## Dependencies
- Depends conceptually on external documentation locations remaining valid.

## Integration Points
- Acts as an entrypoint for humans browsing the `Modules` directory.

## Risks
- External wiki links can drift or move.
- The file contains no repo-local fallback detail.

## Test/Build Signals
- No build or test behavior.
