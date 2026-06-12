# Research: sources/cmake/Modules/ITKCompatibility.cmake

## Purpose
This file is a narrowly scoped compatibility shim for old ITK versions. Its only job is to define `TIFF_RIGHT_VERSION` to work around a historical bug in ITK releases earlier than 3.0.

## Important APIs/data structures
- Single variable assignment: `set(TIFF_RIGHT_VERSION 1)`.
- No functions, macros, or complex data structures.

## Control flow
There is effectively no control flow. The file is evaluated top to bottom and unconditionally sets one variable.

## Dependencies
- Depends only on being included by build logic that still expects this workaround variable.
- The file comment indicates the external dependency is historical ITK behavior, not another CMake module.

## Integration points
Any legacy project or compatibility layer that includes this module gets `TIFF_RIGHT_VERSION` in scope. It likely affects conditional logic elsewhere that checks for the variable when integrating with old ITK/TIFF combinations.

## Risks
- The main risk is obscurity: because the file is so small, future maintainers may not know whether anything still depends on it.
- If included accidentally in modern code, the variable is mostly harmless but semantically stale.

## Test/build signals
The only signal is the presence of `TIFF_RIGHT_VERSION=1` after inclusion. There are no dedicated tests or validation hooks in the file itself.
