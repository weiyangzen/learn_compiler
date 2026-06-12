# Research: sources/cmake/Modules/FindLibXslt.cmake

## Purpose
`FindLibXslt.cmake` resolves the libxslt transformation library, the optional libexslt extension library, and the `xsltproc` command-line processor. It exposes all three through modern imported targets.

## Important APIs/Data Structures
The main variables are `LibXslt_FOUND`, `LibXslt_VERSION`, `LIBXSLT_LIBRARIES`, `LIBXSLT_DEFINITIONS`, `LIBXSLT_EXSLT_LIBRARIES`, `LIBXSLT_EXSLT_DEFINITIONS`, `LIBXSLT_INCLUDE_DIR`, `LIBXSLT_EXSLT_INCLUDE_DIR`, and `LIBXSLT_XSLTPROC_EXECUTABLE`. Imported targets are `LibXslt::LibXslt`, `LibXslt::LibExslt`, and `LibXslt::xsltproc`. `PC_LIBXSLT_*` and `PC_LIBXSLT_EXSLT_*` capture `pkg-config` output.

## Control Flow
The module first queries `pkg-config` for `libxslt` and uses the resulting include, library, and compiler flags as hints. It preserves old cache compatibility by mapping a preexisting `LIBXSLT_LIBRARIES` value into `LIBXSLT_LIBRARY` if necessary. It then locates the main headers/library, repeats the process for `libexslt`, and searches for `xsltproc`. Version resolution prefers `pkg-config`’s version string; if absent, it falls back to parsing `libxslt/xsltconfig.h` for `LIBXSLT_DOTTED_VERSION`. `find_package_handle_standard_args()` validates the main libxslt pair only. After success, the module publishes imported targets for the main library, the extension library, and the executable when available.

## Dependencies
It depends on `PkgConfig` and `FindPackageHandleStandardArgs.cmake`. Unlike the libxml2 module, it does not attempt to verify that `pkg-config` and direct path discovery selected the exact same installation before reusing compile flags.

## Integration Points
Projects can link `LibXslt::LibXslt` alone or pair it with `LibXslt::LibExslt` when extension functions are required. `LibXslt::xsltproc` is useful in custom commands that generate transformed output during the build.

## Risks
`LibXslt_FOUND` only proves that the main libxslt header and library were found; the exslt library may still be missing or mismatched. Because `pkg-config` flags are applied directly, mixed installations can leak compile options from one package while linking another. No compile test validates the discovered library pair or the optional `xsltproc`/library coherence.

## Test/Build Signals
The main signals are successful `pkg-config` lookup, path resolution for the main headers and library, and version extraction from either `pkg-config` or `xsltconfig.h`. Additional signals come from optional discovery of `libexslt` and `xsltproc`.
