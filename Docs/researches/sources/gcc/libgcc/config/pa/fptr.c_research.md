# Research: sources/gcc/libgcc/config/pa/fptr.c

## Purpose
This file canonicalizes PA-RISC ELF32 function pointers so pointer comparisons work even when a function is referenced through unresolved function descriptors (plabels).

## Important APIs/Data Structures
The main API is hidden `unsigned int __canonicalize_funcptr_for_compare(fptr_t)`. Supporting pieces include `_dl_read_access_allowed`, macros to decode branch fields, the static `fixup_plabel[2]`, and assumptions about PLT/GOT layout and `_dl_runtime_resolve`.

## Control Flow
The function first returns early for sentinel values, low addresses, or direct code pointers without the plabel bit. For descriptor-style pointers, it validates readability, reads the plabel words, and checks whether the descriptor has already been resolved by comparing its GOT-derived target against `_GLOBAL_OFFSET_TABLE_`. If unresolved, it scans known offsets in the dynamic linker trampoline for a `bl` instruction, decodes the displacement to locate the fixup routine, builds a synthetic plabel for that fixup function, invokes it with the runtime `link_map` and relocation offset, and finally returns the now-resolved function address from the original plabel.

## Dependencies
This code depends on internal, undocumented GNU linker and dynamic-loader details for parisc Linux, plus PA-specific `proberi` and instruction encodings. It also requires `_GLOBAL_OFFSET_TABLE_` and the expected trampoline template shape.

## Integration Points
GCC or libgcc uses this helper to compare function pointers reliably on PA-RISC ELF32 where function descriptors can obscure the underlying code address.

## Risks
The file explicitly warns that it is tightly bound to undocumented loader internals. Changes in glibc's parisc dynamic loader, PLT stub layout, or linker templates can silently break canonicalization. Returning `~0` on an unexpected trampoline shape is also a brittle failure mode.

## Test/Build Signals
Signals include successful hidden-symbol linkage into PA binaries and runtime tests that compare unresolved and resolved function pointers, including pointers to imported symbols through PLT stubs.
