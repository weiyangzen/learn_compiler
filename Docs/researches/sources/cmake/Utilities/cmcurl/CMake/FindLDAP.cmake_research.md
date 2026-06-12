# Research: sources/cmake/Utilities/cmcurl/CMake/FindLDAP.cmake

## Purpose
This module locates LDAP support libraries for cmcurl and wraps them into `CURL::ldap`. It specifically handles the common split between `ldap` and `lber` libraries.

## Important APIs/Data Structures
Important inputs are `LDAP_INCLUDE_DIR`, `LDAP_LIBRARY`, and `LDAP_LBER_LIBRARY`. Outputs are `LDAP_FOUND`, `LDAP_VERSION`, `_ldap_*` variables, and interface target `CURL::ldap`.

## Control Flow
The module first tries pkg-config for both `ldap` and `lber`. If that fails, it temporarily clears `CMAKE_SYSTEM_FRAMEWORK_PATH` on Apple to avoid the problematic SDK LDAP framework stubs, then runs `find_path` and `find_library` for both libraries. It parses `ldap_features.h` for version components, validates with `find_package_handle_standard_args`, and exports a target linking both libraries.

## Dependencies
It depends on `PkgConfig`, `FindPackageHandleStandardArgs`, and platform LDAP installations. The Apple framework workaround relies on CMake framework-path behavior.

## Integration Points
Consumers link `CURL::ldap` and inherit the required include path and both link libraries. This module directly influences whether cmcurl can enable LDAP-related protocols or authentication features.

## Risks
Apple SDK behavior is explicitly hazardous here; without the framework-path workaround the build can recurse through stub headers. The module also strips pkg-config module metadata in manual mode, so packaging output differs by discovery path.

## Test/Build Signals
The configure stage provides the main signals via status output and `LDAP_FOUND`. The need for both `ldap` and `lber` means partial installs fail fast during configuration.
