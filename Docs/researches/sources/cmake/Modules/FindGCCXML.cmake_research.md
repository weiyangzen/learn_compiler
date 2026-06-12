# Research: sources/cmake/Modules/FindGCCXML.cmake

## Purpose
`FindGCCXML.cmake` is a compatibility finder for the obsolete `gccxml` executable, retained only when policy `CMP0188` permits it.

## Important APIs/data structures
- Cache variable: `GCCXML`.
- Policy state variable: `_FindGCCXML_CMP0188`.
- Test guard variables: `_FindGCCXML_testing`, `_FindGCCXML_included`.

## Control flow
The module first reads policy `CMP0188` and immediately errors if it is `NEW`, explicitly signaling removal. In its internal testing mode it short-circuits. Otherwise it runs `find_program(GCCXML ...)` with registry and common Windows install hints and marks the result advanced. There is no `find_package_handle_standard_args()` call, so consumers inspect `GCCXML` directly.

## Dependencies
- Policy `CMP0188`
- Windows registry lookup for Kitware GCC_XML installs

## Integration points
- Existing legacy projects can still call `find_package(GCCXML)` in old-policy contexts and then invoke `${GCCXML}` directly.
- The module’s own documentation points users toward direct `find_program(castxml)` in new code.

## Risks
- It is intentionally deprecated/removed under modern policy, so long-term compatibility is poor.
- No standardized `*_FOUND` variable is produced, which differs from most modern find-modules.

## Test/build signals
- In allowed-policy contexts, success is simply a non-empty `GCCXML` executable path.
- In disallowed-policy contexts, configuration aborts immediately with a fatal error.
