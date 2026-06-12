# Research: sources/cmake/Modules/FindMPI.cmake

## Purpose

`FindMPI.cmake` is CMake's full-featured MPI discovery module. It locates MPI runtime launchers, compiler wrappers, headers, module files, libraries, and optional runtime metadata for C, CXX, MPICXX, and Fortran. It also validates candidate settings by compiling or running probe programs before publishing result variables and imported targets such as `MPI::MPI_C`.

## Important APIs/data structures

- Public entry point: `find_package(MPI [COMPONENTS ...])`.
- Imported targets: `MPI::MPI_C`, `MPI::MPI_CXX`, `MPI::MPI_Fortran`.
- Core result variables: `MPI_FOUND`, `MPI_<lang>_FOUND`, `MPI_<lang>_COMPILER`, `MPI_<lang>_COMPILE_OPTIONS`, `MPI_<lang>_COMPILE_DEFINITIONS`, `MPI_<lang>_INCLUDE_DIRS`, `MPI_<lang>_LINK_FLAGS`, `MPI_<lang>_LIBRARIES`, `MPIEXEC_EXECUTABLE`, `MPIEXEC_NUMPROC_FLAG`, `MPIEXEC_MAX_NUMPROCS`.
- Key helper functions/macros:
  - `_MPI_check_compiler`: interrogates wrapper compilers with vendor-specific query flags.
  - `_MPI_interrogate_compiler`: parses wrapper output into compile options, definitions, include paths, link flags, and libraries.
  - `_MPI_guess_settings`: Windows-only fallback for MSMPI and old MPICH2 layouts.
  - `_MPI_split_include_dirs`, `_MPI_assemble_include_dirs`, `_MPI_assemble_libraries`: normalize discovered settings into final variables.
  - `_MPI_create_imported_target`: builds `MPI::MPI_<lang>` interface targets.
  - `_MPI_try_staged_settings` and `_MPI_check_lang_works`: compile or run bundled probe sources to validate settings and detect capabilities.
- Internal state is mostly represented as cache variables and per-language lists such as `MPI_<lang>_LIB_NAMES`, `MPI_<lang>_COMPILER_INCLUDE_DIRS`, `MPI_<lang>_WORKS`, and `MPI_<lang>_HAVE_*`.

## Control flow

The module runs a staged search.

1. It initializes compiler-wrapper name lists for many vendors and finds `mpiexec` first to derive an installation hint root.
2. It translates legacy variables into the newer per-language variables for backward compatibility.
3. For each enabled/requested language, it tries implicit MPI support first by compiling a test program with the normal project compiler.
4. If implicit support fails, it searches for an MPI wrapper compiler, interrogates it with flags such as `-showme:compile`, `-compile-info`, `-show`, or Cray-specific queries, and parses the emitted command lines.
5. If wrapper discovery fails, it optionally falls back to `pkg-config`, then to explicit Windows guessing logic for MSMPI or MPICH2.
6. It assembles include directories and libraries, creates imported targets, and re-validates the resulting configuration with `try_compile`.
7. If validation succeeds, it extracts optional metadata:
   - MPI version from compiled probe binaries.
   - MPICXX binding availability.
   - Fortran binding availability and optional capability flags.
   - Runtime library version strings via `MPI_Get_library_version` if requested.
8. It finalizes per-language `find_package_handle_standard_args` results, then computes overall `MPI_FOUND` and backward-compatible legacy variables.

## Dependencies

- Includes `FindPackageHandleStandardArgs` and optionally `PkgConfig`.
- Uses CMake built-ins heavily: `find_program`, `find_library`, `find_path`, `try_compile`, `try_run`, `execute_process`, `file(STRINGS)`, `cmake_host_system_information`, and cache manipulation.
- Reads bundled probe sources from `${CMAKE_ROOT}/Modules/FindMPI`, including `test_mpi.c`, `libver_mpi.c`, and Fortran `.in` templates referenced by `_MPI_try_staged_settings`.
- Relies on compiler-specific variables like `CMAKE_<LANG>_COMPILER_ID`, `CMAKE_INCLUDE_FLAG_<LANG>`, and implicit link directory variables.

## Integration points

- Consumed directly by project `find_package(MPI ...)` calls.
- Produces imported interface targets that downstream targets link against.
- Integrates with cluster and vendor environments through environment variables such as `MPI_HOME`, `I_MPI_ROOT`, `MSMPI_*`, `I_MPI_CC`, and `MPICH_CC`.
- Uses `mpiexec` settings for downstream test or execution logic.
- Supports legacy callers by mapping old variables like `MPI_LIBRARY`, `MPI_EXTRA_LIBRARY`, and `MPI_COMPILE_FLAGS` onto the newer model.

## Risks

- Wrapper parsing is heuristic and vendor-specific; unusual wrapper output or future format changes can break extraction.
- The module mutates environment variables temporarily during wrapper interrogation, which is necessary for some MPI distributions but increases subtle platform risk.
- Runtime capability discovery depends on `try_run`, so cross-compiling or restricted execution environments reduce fidelity.
- Windows guessing logic is intentionally narrow and may miss modern or custom MPI layouts that do not expose expected registry keys or environment variables.
- The module maintains a large backward-compatibility surface, so seemingly small changes can regress old projects or obscure cache interactions.

## Test/build signals

- Positive signal is not just file presence; every language goes through `try_compile` validation via `_MPI_check_lang_works`.
- Optional runtime signals come from `try_run` against `libver_mpi` and Fortran capability probes.
- Version extraction for C/CXX reads sentinel strings embedded in `test_mpi.c`; Fortran uses separate version probes.
- Imported targets are always created, but `MPI_<lang>_FOUND` depends on the validation path succeeding.
- The module exposes failure reasons through `find_package_handle_standard_args`, so configuration logs are the primary debugging surface.
