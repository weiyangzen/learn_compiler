# Research: sources/cmake/Modules/FindGSL.cmake

## Purpose
`FindGSL.cmake` discovers the GNU Scientific Library and its CBLAS companion library, resolves version information, and exposes imported targets for both the main numerical API and its BLAS dependency.

## Important APIs/Data Structures
Primary outputs are `GSL_FOUND`, `GSL_VERSION`, `GSL_INCLUDE_DIRS`, `GSL_LIBRARIES`, cache entries like `GSL_LIBRARY*`, `GSL_CBLAS_LIBRARY*`, and imported targets `GSL::gsl` and `GSL::gslcblas`. Inputs include `GSL_ROOT_DIR`, environment fallback `GSL_ROOT_DIR`, and optional `gsl-config`.

## Control Flow
The module first imports a root hint from the environment, then decides whether pkg-config should seed discovery. It finds headers and release/debug variants of both libraries, populates result variables, and resolves the version from either `gsl-config --version` or `gsl/gsl_version.h`. `find_package_handle_standard_args` validates the include dir plus both libraries. Finally, the module constructs imported targets, with a Windows-specific branch that distinguishes import libraries and DLLs from generic static or unknown-library usage.

## Dependencies
It depends on `FindPackageHandleStandardArgs` and optionally `PkgConfig`. On Unix-like systems it may execute `gsl-config`. No external helper modules beyond standard CMake machinery are used.

## Integration Points
Downstream projects call `find_package(GSL)` and link against `GSL::gsl`; that target links `GSL::gslcblas` transitively. The module is designed for both custom-prefix installs and system packages.

## Risks
Version extraction depends on external tool availability or header format stability. Windows DLL detection is path-name based and assumes import library naming conventions. Because both `gsl` and `gslcblas` are required, partial installs fail even if a consumer only uses a subset of functionality.

## Test/Build Signals
Useful signals are successful `gsl-config` execution, correct debug/release pairing, and creation of both imported targets. Build failures usually indicate a missing CBLAS companion, an incomplete root prefix, or an inconsistent Windows import-library/DLL installation.
