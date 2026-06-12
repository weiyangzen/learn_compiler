# Research: sources/cmake/Modules/FindOpenCL.cmake

## Purpose

`FindOpenCL.cmake` locates OpenCL headers and libraries and infers the highest supported OpenCL API version by checking which version macros are available in the discovered headers.

## Important APIs/data structures

- Public entry point: `find_package(OpenCL [<version>])`.
- Imported target: `OpenCL::OpenCL`.
- Main result/cache variables:
  - `OpenCL_FOUND`
  - `OpenCL_VERSION`, `OpenCL_VERSION_MAJOR`, `OpenCL_VERSION_MINOR`
  - deprecated `OpenCL_VERSION_STRING`
  - `OpenCL_INCLUDE_DIRS`, `OpenCL_LIBRARIES`
  - `OpenCL_INCLUDE_DIR`, `OpenCL_LIBRARY`
- Key helper:
  - `_FIND_OPENCL_VERSION`

## Control flow

1. Search for headers (`CL/cl.h` or `OpenCL/cl.h`) in common SDK and CUDA-related locations.
2. Call `_FIND_OPENCL_VERSION`, which:
   - uses `CheckIncludeFiles` to determine which header naming convention is present,
   - checks for `CL_VERSION_3_0`, `2_2`, `2_1`, `2_0`, `1_2`, `1_1`, `1_0` symbols in descending order,
   - sets the highest detected version variables.
3. Search for the OpenCL library, with Windows and non-Windows branches split further by pointer size.
4. Populate convenience variables and finalize with `find_package_handle_standard_args`.
5. Create `OpenCL::OpenCL` as a framework-style interface target or a normal imported library target depending on the library path.

## Dependencies

- Includes `CheckIncludeFiles`, `CheckSymbolExists`, `CMakePushCheckState`, and `FindPackageHandleStandardArgs`.
- Uses environment variables for vendor SDK roots such as `AMDAPPSDKROOT`, `INTELOCLSDKROOT`, `CUDA_PATH`, and others.

## Integration points

- Downstream projects link `OpenCL::OpenCL` or consume the raw include/library variables.
- Version requests in `find_package(OpenCL <version>)` are enforced against header macro detection, not runtime interrogation.

## Risks

- Version detection is header-based, so it reflects the SDK headers found, not necessarily the runtime ICD behavior on the target system.
- The path hints are strongly biased toward older vendor SDK environment variables and CUDA installs.
- There is no compile or runtime validation beyond symbol existence in headers.

## Test/build signals

- Positive signals are presence of both header and library plus a version satisfying any requested constraint.
- `_FIND_OPENCL_VERSION` provides the core semantic signal by detecting the highest available `CL_VERSION_*` macro.
- Framework detection changes the shape of the imported target but not the top-level success criterion.
