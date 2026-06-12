# Research: sources/cmake/Utilities/cmcurl/CMake/FindLibidn2.cmake

## Purpose
This module locates libidn2 and presents it to cmcurl as `CURL::libidn2`, enabling IDN support through a uniform imported target.

## Important APIs/Data Structures
Inputs are `LIBIDN2_INCLUDE_DIR` and `LIBIDN2_LIBRARY`. Outputs are `LIBIDN2_FOUND`, `LIBIDN2_VERSION`, `_libidn2_*` variables, and `CURL::libidn2`.

## Control Flow
The script first probes pkg-config for `libidn2`. If that fails, it performs `find_path`/`find_library`, parses `IDN2_VERSION` from `idn2.h`, validates the result, and creates an imported target carrying include and link settings.

## Dependencies
It depends on `PkgConfig`, `FindPackageHandleStandardArgs`, and a system libidn2 installation. Manual detection assumes version macros live in the public header.

## Integration Points
The imported target can be linked by cmcurl targets that enable IDN support. The script also feeds pkg-config metadata into exported target properties when discovery used pkg-config.

## Risks
Header parsing for version extraction is brittle if upstream changes macro names or header layout. As with several similar modules, the actual link interface in manual mode may differ slightly from pkg-config mode if transitive libraries are needed.

## Test/Build Signals
The configuration stage is the key signal: `LIBIDN2_FOUND` plus `CURL::libidn2` indicate success. There is no dedicated runtime validation in this subset.
