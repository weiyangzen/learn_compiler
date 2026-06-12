# Research: sources/cmake/Modules/FindHg.cmake

## Purpose
`FindHg.cmake` locates the Mercurial client executable and defines a helper macro for querying working-copy revision metadata during configuration.

## Important APIs/Data Structures
Public outputs are `Hg_FOUND`, `Hg_VERSION`, `HG_EXECUTABLE`, deprecated aliases `HG_FOUND` / `HG_VERSION_STRING`, and macro `HG_WC_INFO(dir prefix)`. The macro populates `<prefix>_WC_CHANGESET`, `<prefix>_WC_REVISION`, and raw `<prefix>_WC_DATA`.

## Control Flow
The module finds `hg`, including a Windows registry hint for TortoiseHg, then marks the cache entry advanced. If the executable exists, it temporarily forces locale variables to C-like settings, executes `hg --version`, rejects invalid Win32 stubs, parses the version string, and defines `HG_WC_INFO`. That macro later runs `hg id -i -n` in a caller-specified working directory, reports `SEND_ERROR` on failure, and regex-splits the command output into revision and changeset fields. Final package validation uses `find_package_handle_standard_args`.

## Dependencies
It depends on the Mercurial CLI behavior, Windows registry lookup, and `FindPackageHandleStandardArgs`. Locale adjustment is part of the implementation contract because version text parsing expects English output.

## Integration Points
Projects use `find_package(Hg)` and then invoke `HG_WC_INFO` to stamp binaries or documentation with revision metadata from a Mercurial checkout.

## Risks
The version regex is specific to Mercurial's output format. `HG_WC_INFO` treats query failure as `SEND_ERROR`, which can be too disruptive for optional metadata use. The macro also assumes the `hg id -i -n` output layout remains stable.

## Test/Build Signals
Good signals are a parsed `Hg_VERSION` and successful `HG_WC_INFO` expansion producing revision and changeset data. Failures come from missing `hg`, localized output not normalized by the environment changes, or invoking the macro outside a valid Mercurial working copy.
