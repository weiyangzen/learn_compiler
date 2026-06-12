# Research: sources/cmake/Modules/FindProducer.cmake

## Purpose
`FindProducer.cmake` locates the obsolete Producer graphics/windowing library and its headers, mainly for legacy OpenSceneGraph-era projects.

## Important APIs/data structures
- Public entrypoint: `find_package(Producer)`.
- Result variable: `Producer_FOUND`.
- Cache variables: `PRODUCER_INCLUDE_DIR`, `PRODUCER_LIBRARY`.
- Hint variables: environment `PRODUCER_DIR`, `OSG_DIR`, `OSGDIR`.

## Control flow
The module uses `find_path()` to resolve `Producer/CameraGroup` and `find_library()` to resolve `Producer`, consulting Producer- and OSG-oriented environment variables and a few framework/`/opt` fallback paths. It then calls `find_package_handle_standard_args()` with the include dir and library.

## Dependencies
- `FindPackageHandleStandardArgs.cmake`.
- Historical environment-variable conventions shared with OSG-related modules.

## Integration points
- Legacy projects can wrap `PRODUCER_INCLUDE_DIR` and `PRODUCER_LIBRARY` in an interface target.
- The module aligns with OSG install-root hints so a shared prefix can satisfy multiple related finders.

## Risks
- The library is obsolete and unmaintained; search logic reflects historical layouts.
- No imported target or version detection is provided.
- The Windows registry hint names reference `OpenThreads_ROOT`/`OSG_ROOT` rather than Producer-specific registry state, reflecting legacy coupling.

## Test/build signals
- Successful header and library lookup are the only direct signals.
- `find_package_handle_standard_args()` provides the final package usability verdict.
