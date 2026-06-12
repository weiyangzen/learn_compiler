# Research: sources/cmake/Modules/FindMsys.cmake

## Purpose

`FindMsys.cmake` locates an MSYS installation on Windows and exposes its root path for use by other find modules. It is a helper module rather than a package-integration module for linking libraries.

## Important APIs/data structures

- Public entry point: `find_package(Msys)`.
- Result variables:
  - `Msys_FOUND`
  - `MSYS_INSTALL_PATH`
- Internal probe variable:
  - `MSYS_CMD`, expected to resolve to `msys2_shell.cmd`

## Control flow

1. Only performs work on `WIN32`.
2. If `MSYS_INSTALL_PATH` is already set, derives a candidate `MSYS_CMD` from it.
3. Searches for `msys2_shell.cmd` in common MSYS2 locations and the Git for Windows registry key.
4. Derives `MSYS_INSTALL_PATH` as the directory containing that script.
5. Marks `MSYS_CMD` advanced and sets `Msys_FOUND` based on both variables being non-empty.

The module does not call `find_package_handle_standard_args`; it implements success logic manually.

## Dependencies

- Windows-only logic.
- Uses `find_program`, `get_filename_component`, and a registry-backed `PATHS` hint for Git for Windows.

## Integration points

- Intended to be called by other find modules that need to search inside MSYS-managed `usr/bin` or similar paths.
- The documentation example shows feeding `${MSYS_INSTALL_PATH}/usr/bin` into `find_program`.

## Risks

- Discovery is path- and installer-layout-specific; nonstandard MSYS locations are only found if the caller seeds `MSYS_INSTALL_PATH`.
- Git for Windows is treated as a source of MSYS shell tooling, which may not match a full MSYS2 installation layout for all consumers.
- Because success is manual rather than FPHSA-based, diagnostics are minimal.

## Test/build signals

- Success is just presence of `msys2_shell.cmd` and its parent directory.
- There is no compile or execution probe because the module only reports an installation path.
