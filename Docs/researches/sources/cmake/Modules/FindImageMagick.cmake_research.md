# Research: sources/cmake/Modules/FindImageMagick.cmake

## Purpose
`FindImageMagick.cmake` finds ImageMagick executables and optional API components (`Magick++`, `MagickWand`, `MagickCore`), normalizes include/library/compile options, and exposes imported targets for the API libraries.

## Important APIs/Data Structures
Public outputs include `ImageMagick_FOUND`, `ImageMagick_VERSION`, `ImageMagick_INCLUDE_DIRS`, `ImageMagick_LIBRARIES`, `ImageMagick_COMPILE_OPTIONS`, per-component `ImageMagick_<component>_*` variables, and imported targets `ImageMagick::Magick++`, `ImageMagick::MagickWand`, and `ImageMagick::MagickCore`. Important helpers are `FIND_IMAGEMAGICK_API`, `FIND_IMAGEMAGICK_EXE`, and `_ImageMagick_GetVersion`.

## Control Flow
The module optionally initializes pkg-config, then defines helpers for API and executable discovery. `FIND_IMAGEMAGICK_API` resolves component headers, arch-specific include directories, libraries, compile flags, and imported targets; `FIND_IMAGEMAGICK_EXE` looks for a named executable inside a common executable directory; `_ImageMagick_GetVersion` prefers `mogrify -version` output and falls back to parsing `version.h` headers. Actual work begins by finding `ImageMagick_EXECUTABLE_DIR`, iterating requested components plus a default backward-compatible executable set, collecting required variables, then validating the package with `find_package_handle_standard_args`. Finally it populates deprecated compatibility cache entries for old `IMAGEMAGICK_*` variable names.

## Dependencies
Dependencies include `PkgConfig`, `FindPackageHandleStandardArgs`, Windows registry hints, and a wide range of historical ImageMagick library naming patterns across versions 6 and 7 and quantum/HDRI variants.

## Integration Points
Projects use `find_package(ImageMagick COMPONENTS ...)` either to invoke executables like `mogrify` and `convert` or to link against one of the API libraries via imported targets. The module supports mixed tool-plus-library workflows common in image-processing build steps.

## Risks
The library-name matrix is large and manually curated, so packaging drift is a persistent risk. The executable-discovery logic assumes a cohesive installation rooted at one executable directory; split installs may not resolve all requested tools. Version fallback from headers concatenates old macro fragments and can produce surprising results on unusual releases.

## Test/Build Signals
Positive signals are a found executable directory, per-component `FOUND` flags, populated include/library lists, and a resolved `ImageMagick_VERSION` from either `mogrify` or headers. Failure typically comes from API headers living outside the searched suffixes, registry hints pointing at stale Windows installs, or requested components not being present in the same ImageMagick deployment.
