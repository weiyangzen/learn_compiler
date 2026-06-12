# Research: sources/cmake/Modules/FindBLAS.cmake

## Purpose

`FindBLAS.cmake` is CMake’s large compatibility layer for locating an implementation of the BLAS API across many vendors, ABIs, integer widths, threading models, and packaging styles. It abstracts that search behind a single `find_package(BLAS)` call and emits the libraries and link flags required to consume the discovered implementation.

## Important APIs/Data Structures

- Public result variables:
  `BLAS_FOUND`, `BLAS_LIBRARIES`, `BLAS_LINKER_FLAGS`, `BLAS95_FOUND`, and `BLAS95_LIBRARIES`.
- Imported target helper:
  `_add_blas_target()` creates `BLAS::BLAS` as an `INTERFACE IMPORTED` target with link libraries and link options.
- Core probe function:
  `CHECK_BLAS_LIBRARIES(LIBRARIES _prefix _name _flags _list _deps _addlibdir _subdirs)`.
  This is the engine that finds candidate libraries, composes dependency/linker-flag sets, and performs link checks.
- Input knobs:
  `BLA_VENDOR`, `BLA_STATIC`, `BLA_F95`, `BLA_PREFER_PKGCONFIG`, `BLA_PKGCONFIG_BLAS`, `BLA_SIZEOF_INTEGER`, and `BLA_THREAD`.
- Support probes:
  `CheckFortranFunctionExists` or `CheckFunctionExists` are chosen based on enabled languages.
- Vendor search tables:
  the module encodes explicit branch logic for MKL, OpenBLAS, ArmPL, AOCL, ATLAS, ACML, Apple Accelerate, NVPL, NVHPC, libblastrampoline, Generic BLAS, and many others.

## Control Flow

- The module first verifies that at least one of C, C++, or Fortran is enabled; otherwise it reports a required-package error or early “not found”.
- If `BLA_PREFER_PKGCONFIG` is enabled, it tries `pkg-config` first and returns immediately on success.
- `CHECK_BLAS_LIBRARIES()` performs the repeatable low-level work:
  adjusts library suffix search behavior for static vs shared modes,
  appends platform-specific implicit library directories,
  resolves each library token with `find_library()` unless it is already a linker flag,
  sets `CMAKE_REQUIRED_LIBRARIES`,
  and link-checks a representative BLAS symbol (`sgemm`, `dgemm`, or `sgemm_f95`) before accepting the combination.
- The main body normalizes vendor choice, integer-size preference, and thread-mode preference, with fatal validation for unsupported `BLA_SIZEOF_INTEGER` or `BLA_THREAD` values.
- It first checks for implicitly linked BLAS if the vendor is `All`.
- It then walks vendor-specific branches in sequence until one fills `BLAS_LIBRARIES`.
  The most complex branch is Intel MKL, which builds candidate library combinations from ABI width, threading mode, static/shared mode, OS, compiler family, and `MKLROOT`.
- Additional branches cover many historical and modern vendor packages, each translating vendor-specific naming conventions into calls to `check_blas_libraries()`.
- For `BLA_F95`, the module redirects the required-variable logic to `BLAS95_LIBRARIES` and mirrors success back into `BLAS_FOUND`.
- Placeholder values representing implicitly linked BLAS are normalized back to an empty library list before final result reporting.
- `find_package_handle_standard_args()` produces the final package result, then `_add_blas_target()` creates `BLAS::BLAS` when appropriate.

## Dependencies

- Built-in CMake commands:
  `find_library`, `find_package`, `file(GLOB)`, `message`, `set_target_properties`, and numerous list/string utilities.
- Support modules:
  `CheckFortranFunctionExists.cmake` or `CheckFunctionExists.cmake`,
  `FindPackageHandleStandardArgs`,
  `PkgConfig`, `Threads`, `OpenMP`, and vendor-specific package configs like `nvpl` when applicable.
- Compiler/language state:
  logic differs depending on whether Fortran is enabled, because symbol probes test either the native Fortran symbol or the C-style suffixed form.
- Environment variables:
  `BLA_VENDOR` and especially `MKLROOT` materially influence discovery.

## Integration Points

- This module is a central dependency of higher-level math find-modules such as `FindArmadillo.cmake`, which may call `find_package(BLAS QUIET)` as a substep.
- Consumer projects normally integrate through `BLAS::BLAS`, which captures both libraries and raw linker flags.
- Vendor-specific environment setup scripts, especially for MKL, influence successful integration more than caller code does.
- Package managers exposing BLAS through `pkg-config` can short-circuit the rest of the vendor search matrix when `BLA_PREFER_PKGCONFIG` is used.

## Risks

- The module’s behavior is highly branchy and vendor-order dependent. For `BLA_VENDOR=All`, the first successfully linked implementation wins, which may not be the one a user expected.
- Link checks validate only representative symbols, not full runtime correctness or ABI compatibility, so a successful probe can still hide runtime mismatches.
- Vendor branches depend on environment variables, compiler IDs, platform-specific library names, and historical packaging conventions; these paths are fragile when vendor distributions change layout.
- Integer-size and thread-model support are incomplete across vendors. Some branches explicitly fatal on unsupported combinations, while others silently never match.
- Static linking can pull in extra dependencies like threading or OpenMP libraries, making the found set sensitive to toolchain and package completeness.

## Test/Build Signals

- Positive signal:
  `BLAS_FOUND` true and a usable `BLAS::BLAS` target or `BLAS_LIBRARIES` / `BLAS_LINKER_FLAGS` pair.
- Negative signal:
  failure from `find_package_handle_standard_args()` after exhausting candidate vendors, or early fatal errors for unsupported language state or invalid input-variable values.
- Probe signal:
  every accepted result has passed a link test for a BLAS routine, which is stronger than path-only discovery but still limited to link-time validation.
- Variant signal:
  `BLAS95_FOUND` and `BLAS95_LIBRARIES` indicate successful discovery of the Fortran 95 interface rather than only the base BLAS API.
