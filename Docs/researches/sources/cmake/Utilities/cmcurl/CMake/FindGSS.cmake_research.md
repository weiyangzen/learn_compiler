# Research: sources/cmake/Utilities/cmcurl/CMake/FindGSS.cmake

## Purpose
This module finds a GSS/Kerberos implementation and classifies it as GNU or MIT so cmcurl can enable GSS authentication support with the right headers, libraries, and metadata.

## Important APIs/Data Structures
Key inputs are `GSS_ROOT_DIR` and the environment variant of the same name. Important outputs are `GSS_FOUND`, `GSS_VERSION`, `_gss_flavour`, `_gss_INCLUDE_DIRS`, `_gss_LIBRARIES`, `_gss_LIBRARY_DIRS`, and imported target `CURL::gss` with custom property `CURL_GSS_FLAVOUR`.

## Control Flow
The module first tries pkg-config for either `gss` or `mit-krb5-gssapi`. If that fails, it looks for `krb5-config` and interrogates it for cflags, libs, version, and vendor; otherwise it falls back to manual header/library discovery, distinguishing MIT from GNU by header layout and platform-specific library names. After determining flavor and version, it validates the find and exports an interface target with the resolved link/interface data.

## Dependencies
It depends on `PkgConfig`, `CheckIncludeFile`, `CheckIncludeFiles`, `CheckTypeSize`, optional `krb5-config`, optional Windows registry access, and `FindPackageHandleStandardArgs`. It also depends heavily on host-specific Kerberos installation conventions.

## Integration Points
cmcurl’s authentication feature selection can consume `CURL::gss` and inspect `CURL_GSS_FLAVOUR` to adapt behavior. The module bridges multiple discovery ecosystems into one uniform target for the rest of the build.

## Risks
This is one of the most complex find-modules in the subset, and it contains many platform branches and heuristics. Flavor misdetection would be serious because it changes header expectations and library names. The script will `FATAL_ERROR` if it cannot classify a found implementation as GNU or MIT.

## Test/Build Signals
The main signals are configure-time status messages showing whether pkg-config or `krb5-config` succeeded, plus creation of `CURL::gss`. Failure happens early in configure through classification errors or standard-args validation.
