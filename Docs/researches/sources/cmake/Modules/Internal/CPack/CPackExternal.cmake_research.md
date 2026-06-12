# Research: sources/cmake/Modules/Internal/CPack/CPackExternal.cmake

## Purpose
This internal helper selects a compatible version of the CPack External generator API based on requested and known version lists.

## Important APIs/Data Structures
- Inputs: `CPACK_EXTERNAL_REQUESTED_VERSIONS`, `CPACK_EXTERNAL_KNOWN_VERSIONS`.
- Outputs: `CPACK_EXTERNAL_SELECTED_MAJOR`, `_MINOR`, `_VERSION`.
- Version strings are expected in `major.minor` form.

## Control Flow
If requested versions are provided, the file scans them in order, parses each into major/minor components, then scans known versions for the first entry with the same major and a minor version greater than or equal to the requested one. If nothing matches, it fails fatally. Without requested versions, it simply chooses the first known version and parses it into selected major/minor components.

## Dependencies
- Requires caller-populated requested/known version lists.

## Integration Points
- Used inside the External CPack generator flow to negotiate the API version implemented by an external tool or script.

## Risks
- Version matching is simple major/minor string parsing only; any different format is ignored.
- The behavior depends on the order of `CPACK_EXTERNAL_KNOWN_VERSIONS` when no explicit request is given.

## Test/Build Signals
- Success sets the selected version variables.
- Incompatible requests trigger `Could not find a suitable version in CPACK_EXTERNAL_REQUESTED_VERSIONS`.
