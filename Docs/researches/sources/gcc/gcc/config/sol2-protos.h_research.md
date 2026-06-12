# Research: sources/gcc/gcc/config/sol2-protos.h

## Purpose
This header declares the Solaris support entry points shared across generic target code, C-family front ends, and the optional C++ specialization.

## Important APIs/Data Structures
- Generic Solaris backend hooks: `solaris_assemble_visibility`, `solaris_elf_asm_comdat_section`, `solaris_file_end`, `solaris_insert_attributes`, and `solaris_output_init_fini`.
- C-family front-end hook `solaris_register_pragmas`.
- C++ mangling hook `solaris_cxx_decl_mangling_context`.

## Control Flow
The file contains declarations only. Its role in control flow is to let target headers install hooks and let language-specific files call into the shared Solaris support modules without introducing include-order or circular-dependency problems.

## Dependencies
The prototypes rely on GCC tree types and `FILE *`, so consumers must include the usual GCC core headers first. Implementations live in `sol2.cc`, `sol2-c.cc`, and `sol2-cxx.cc`.

## Integration Points
`sol2.h` and `sparc/sol2.h` use these declarations when binding target hooks such as visibility emission, attribute insertion, and pragma registration. Front-end and back-end Solaris code both depend on this narrow interface layer.

## Risks
The header is small, but any signature drift between declarations and implementations would break Solaris-targeted builds in multiple front ends. Because the hooks are referenced from macros, some mismatches could surface only in certain target/language combinations.

## Test/Build Signals
The main build signal is clean compilation and linking of Solaris-targeted front ends and back ends. Indirect runtime signals come from any feature that depends on these hooks: pragmas, visibility directives, COMDAT handling, and C++ mangling quirks.
