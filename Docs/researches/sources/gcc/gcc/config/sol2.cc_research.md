# Research: sources/gcc/gcc/config/sol2.cc

## Purpose
This file contains the shared Solaris target support implementation used behind several hooks: deferred pragma-driven attributes, `.init`/`.fini` emission, visibility directives, Sun assembler COMDAT group handling, and end-of-file cleanup.

## Important APIs/Data Structures
- Pending attribute lists `solaris_pending_aligns`, `solaris_pending_inits`, and `solaris_pending_finis`.
- Hook functions `solaris_insert_attributes`, `solaris_output_init_fini`, `solaris_assemble_visibility`, `solaris_elf_asm_comdat_section`, and `solaris_file_end`.
- COMDAT support structure `comdat_entry`, hasher `comdat_entry_hasher`, and table `solaris_comdat_htab`.
- Helper traversal callback `solaris_define_comdat_signature`.

## Control Flow
During declaration processing, `solaris_insert_attributes` matches queued pragma requests against just-created declarations and attaches attributes or preserve flags. During assembly emission, `solaris_output_init_fini` writes calls into `.init`/`.fini`, `solaris_assemble_visibility` maps GCC visibilities to Solaris assembler directives, and `solaris_elf_asm_comdat_section` emits Solaris-specific fragmented COMDAT section and group directives while recording group signatures. At file end, `solaris_file_end` traverses the hash table and defines any unreferenced group-signature symbols that Sun `as` still requires.

## Dependencies
The implementation depends on GCC tree/attribute/section/output APIs, string helpers like `concat`, and Solaris assembler quirks documented in comments. It also pairs with `sol2-c.cc` for the pending pragma lists and with `sol2.h` for hook installation.

## Integration Points
`sol2.h` binds these functions into target hooks such as attribute insertion, function-size declaration, visibility output, and named COMDAT section emission. SPARC Solaris uses the same shared support layer through its own `sparc/sol2.h`.

## Risks
The file exists to encode nonstandard Solaris assembler behavior, especially around COMDAT groups and visibility spellings. Those rules are fragile, assembler-dependent, and easy to break by assuming GNU assembler semantics. The pending-attribute queues are also name-based and can retain stale entries if control flow through the front end changes.

## Test/Build Signals
Meaningful signals include Solaris pragma tests, `.init`/`.fini` assembly output checks, symbol visibility tests with Sun `as` versus GNU `as`, and COMDAT/group linkage tests on Solaris toolchains. Build success also confirms the hash-table and hook contracts still match current GCC internals.
