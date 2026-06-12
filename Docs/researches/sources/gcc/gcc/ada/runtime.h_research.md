# Research: sources/gcc/gcc/ada/runtime.h

## Purpose
`runtime.h` is a tiny common header for GNAT runtime C files. It standardizes minimal attributes and enforces the required VxWorks include ordering.

## Important APIs/data structures
- `ATTRIBUTE_UNUSED`
- `ATTRIBUTE_NORETURN`
- Conditional inclusion of `vxWorks.h` before all other headers when building for VxWorks.

## Control flow
There is no runtime logic. The header only provides preprocessor definitions and header-ordering discipline.

## Dependencies
- Depends on compiler support for GCC-style `__attribute__`.
- On VxWorks, depends on the documented requirement that `vxWorks.h` be included first.

## Integration points
- Included by runtime C sources such as `raise.c`, `mkdir.c`, `seh_init.c`, and others that need lightweight shared definitions without pulling in the full compiler `system.h`.

## Risks
- Small as it is, incorrect attribute definitions would ripple through many runtime declarations.
- Violating the VxWorks include-order requirement tends to fail in non-obvious ways, which is why the header centralizes it.

## Test/build signals
- Signal is broad: any runtime file using these attributes or VxWorks headers must still compile cleanly.
