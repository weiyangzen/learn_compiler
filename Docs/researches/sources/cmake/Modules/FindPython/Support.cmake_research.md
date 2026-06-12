# Research: sources/cmake/Modules/FindPython/Support.cmake

## Purpose

`FindPython/Support.cmake` is the implementation engine behind the `FindPython*` module family. It translates the caller’s requested components, version constraints, ABI hints, platform rules, and interactive artifact overrides into concrete interpreter/compiler/development/NumPy results. It also constructs imported targets such as `Python::Interpreter`, `Python::Module`, `Python::Python`, `Python::SABIModule`, and `Python::NumPy`, plus the internal helper that backs `Python_add_library`.

## Important APIs/Data Structures

- Core helper/validation functions:
  - `_PYTHON_GET_ABIFLAGS`: expands `Python_FIND_ABI` tuples into ordered ABI suffix candidates.
  - `_PYTHON_GET_PATH_SUFFIXES`, `_PYTHON_GET_NAMES`, `_PYTHON_GET_FRAMEWORKS`, `_PYTHON_GET_REGISTRIES`: generate search locations and artifact names for CPython, IronPython, and PyPy across POSIX, Windows, and Apple framework layouts.
  - `_PYTHON_GET_CONFIG_VAR`: queries either `python-config` or the interpreter itself for prefix/include/lib/SOABI/SOSABI metadata.
  - `_PYTHON_GET_VERSION`: infers version and ABI from library names or headers.
  - `_PYTHON_VALIDATE_INTERPRETER`, `_PYTHON_VALIDATE_COMPILER`, `_PYTHON_VALIDATE_LIBRARY`, `_PYTHON_VALIDATE_SABI_LIBRARY`, `_PYTHON_VALIDATE_INCLUDE_DIR`: ensure cached or discovered artifacts still exist and satisfy version/ABI/architecture constraints.
  - `_PYTHON_CHECK_DEVELOPMENT_SIGNATURE` and `_PYTHON_COMPUTE_DEVELOPMENT_SIGNATURE`: hash search inputs and discovered artifacts to invalidate stale cache entries.
- Key internal state:
  - `_PYTHON_PREFIX` namespaces every result and cache key.
  - `_${_PYTHON_PREFIX}_FIND_COMPONENTS`, `_${_PYTHON_PREFIX}_FIND_VERSIONS`, `_${_PYTHON_PREFIX}_FIND_IMPLEMENTATIONS`, `_${_PYTHON_PREFIX}_ABIFLAGS`, and `_${_PYTHON_PREFIX}_SIGNATURE` drive all searches.
  - `_${_PYTHON_PREFIX}_CACHED_VARS`, `_${_PYTHON_PREFIX}_REQUIRED_VARS`, and per-component `_REASON_FAILURE` entries capture cache lifecycle and final diagnostics.
  - `_${_PYTHON_PREFIX}_INTERPRETER_PROPERTIES` caches an interpreter identity tuple: implementation id, version triplet, architecture, ABI flags, SOABI/SOSABI, and install directories.
- Public outputs:
  - variables such as `Python_EXECUTABLE`, `Python_VERSION`, `Python_INCLUDE_DIRS`, `Python_LIBRARIES`, `Python_SABI_LIBRARIES`, `Python_NumPy_INCLUDE_DIRS`, `Python_FREE_THREADED`, `Python_SOABI`, and `Python_SOSABI`.
  - imported targets and the generated `__${_PYTHON_PREFIX}_add_library` function.

## Control Flow

1. Initialization validates `_PYTHON_PREFIX` and required major-version state, establishes policy settings, loads `FindPackageHandleStandardArgs`, and defines helper macros/functions.
2. Component normalization expands implied requests:
   - no components means `Interpreter`,
   - `Development` implies `Development.Module` and `Development.Embed`,
   - `NumPy` implies `Interpreter` and, unless `CMP0201` is `NEW`, `Development.Module`.
3. Cross-compilation rules are enforced. Under `CMP0190 NEW`, requesting interpreter/compiler together with development artifacts requires `CMAKE_CROSSCOMPILING_EMULATOR`.
4. Search parameters are computed:
   - candidate versions from the required major,
   - ABI permutations from `Python_FIND_ABI`,
   - lookup strategy from `CMP0094` or `Python_FIND_STRATEGY`,
   - architecture and registry view,
   - implementation list (`CPython`, `IronPython`, `PyPy`),
   - framework/registry/virtualenv/unversioned-name behavior.
5. A search signature is built so cached artifacts can be validated or invalidated when relevant inputs change.
6. Interpreter search runs first when requested:
   - honors explicit absolute overrides,
   - otherwise searches virtualenv, frameworks, registry, hints, and standard paths according to strategy,
   - validates version, ABI, architecture, and executability,
   - extracts runtime metadata and caches interpreter properties,
   - optionally finds a Windows debug interpreter and publishes `Python_INTERPRETER`.
7. Compiler search runs second for IronPython:
   - searches `ipyc` variants,
   - compiles and executes a temporary version probe,
   - verifies compatibility with the interpreter or requested major version.
8. Development search runs next:
   - validates cached library/include artifacts via signatures,
   - honors explicit absolute `Python_LIBRARY`, `Python_SABI_LIBRARY`, and `Python_INCLUDE_DIR`,
   - optionally uses interpreter/config-tool metadata to constrain search roots,
   - finds release/debug import libraries, runtime libraries, and headers,
   - derives final version data and compatibility for `Development.Module`, `Development.SABIModule`, and `Development.Embed`.
9. NumPy search runs last, only when the interpreter is available:
   - locates NumPy headers from explicit input, interpreter queries, or nearby paths,
   - queries `numpy.__version__`,
   - applies `CMP0201` to decide whether `Development.Module` remains a dependency.
10. Final aggregation collects reason strings, mirrors `${_PYTHON_PREFIX}_..._FOUND` into `${_PYTHON_BASE}_..._FOUND`, and calls `find_package_handle_standard_args`.
11. If `CMAKE_ROLE` is `PROJECT`, the file creates imported targets and defines `__${_PYTHON_PREFIX}_add_library`, then restores temporarily modified `CMAKE_FIND_*` variables and pops policies.

## Dependencies

- Uses standard CMake modules and commands heavily:
  - `FindPackageHandleStandardArgs`
  - `find_program`, `find_library`, `find_path`
  - `execute_process`
  - imported target creation via `add_executable`, `add_library`, `set_property`, `target_link_libraries`.
- Depends on external Python tooling at configure time:
  - runnable Python interpreter for metadata probes,
  - `python-config` style scripts on POSIX,
  - Windows registry entries for CPython/Anaconda/IronPython,
  - `mono` for IronPython on non-Windows.
- Depends on platform metadata such as `CMAKE_SIZEOF_VOID_P`, `CMAKE_LIBRARY_ARCHITECTURE`, `CMAKE_CROSSCOMPILING`, `CMAKE_SYSTEM_NAME`, and generator role/configuration behavior.

## Integration Points

- Included by `FindPython.cmake`, `FindPython2.cmake`, and `FindPython3.cmake` style front ends via shared variable contract rather than a pure functional interface.
- Produces the package-level variables and imported targets that downstream CMakeLists files consume directly.
- Implements `Python_add_library` behavior indirectly through `__${_PYTHON_PREFIX}_add_library`, including:
  - choosing `Module` vs `Python` link target,
  - enforcing `USE_SABI` semantics,
  - applying `WITH_SOABI`,
  - setting Windows `.pyd` suffixes and debug postfix behavior.
- Integrates with CMake policy switches to alter behavior without duplicating modules, especially for cross-compiling and NumPy dependency semantics.

## Risks

- The file is large and stateful. Most logic is coordinated through mutable variables in module scope, so regressions can arise from subtle naming or cache invalidation mistakes.
- Configure-time execution is extensive: multiple `execute_process` probes, temporary file generation for IronPython, registry reads, and environment-sensitive searches. That increases nondeterminism and makes failures platform-specific.
- Artifact compatibility is inferred from filenames, header macros, and runtime probes. Unusual distribution layouts or vendor packaging differences can break assumptions about version strings, ABI markers, or config-script output.
- Cross-compilation support is constrained and policy-sensitive. A missing emulator or mismatched host/target artifact mix can lead to confusing partial success.
- The imported-target construction path must stay synchronized with artifact semantics. Incorrect library-type inference, runtime/import library pairing, or platform link options would surface as downstream build failures rather than find-package failures.

## Test/Build Signals

- `find_package_handle_standard_args` is the central final signal for the build: it combines required vars, version range handling, component status, and accumulated failure reasons into the canonical `Python_FOUND` result.
- Per-component `_REASON_FAILURE` cache entries provide granular diagnostics for interpreter, compiler, development artifacts, and NumPy before those are collapsed into the final message.
- Signature hashing is an important correctness signal: if search inputs or artifact paths change, cached results are purged and revalidated instead of silently reused.
- Imported target creation provides an additional build signal: successful configure output is not enough; downstream linkage depends on correctly populated imported locations, include directories, compile definitions, runtime library mapping, and link options.
- The file includes specific platform-sensitive behaviors worth testing in any build matrix:
  - Windows debug interpreter/library handling,
  - Apple framework search order,
  - virtualenv precedence,
  - `CMP0190` cross-compilation behavior,
  - `CMP0201` NumPy dependency changes,
  - free-threaded Python handling through `Python_FREE_THREADED`, `Python_DEFINITIONS`, and `Py_TARGET_ABI3T`.
