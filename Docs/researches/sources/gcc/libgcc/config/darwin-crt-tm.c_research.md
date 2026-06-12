# Research: sources/gcc/libgcc/config/darwin-crt-tm.c

## Purpose
This file provides Darwin runtime plumbing for transactional-memory clone registration. It locates the `__tm_clone_table` Mach-O section for the current image and invokes the libitm registration or deregistration hooks at constructor/destructor time.

## Important APIs/Data Structures
Key structs/types: struct mach_header *mh;. Notable macros/constants: GET_DATA_TMCT(mh,size), WEAK.

## Control Flow
The helper first locates the current image base with `dladdr`, finds the Mach-O `__tm_clone_table` section, adjusts it by the image slide, and returns the live table address. Constructors or destructors then invoke the weak libitm registration hooks only when both the hook and table are present.

## Dependencies
Direct includes: #include "tsystem.h", #include <stddef.h>, #include <dlfcn.h>, #include <mach-o/dyld.h>, #include <mach-o/getsect.h>. Depends on Darwin loader/runtime APIs (`dladdr`, `dlopen`, `_dyld_*`, Mach-O section lookup) and weakly-linked system support functions.

## Integration Points
Its main integration point is the target libgcc archive/shared library, where the backend, linker, or startup sequence expects the named symbol or section fragment to exist.

## Risks
CRT fragments are position-sensitive. Small prologue/epilogue mismatches or section-ordering changes can break process startup, constructor order, or interrupt/exit behavior.

## Test/Build Signals
There is no local self-test in the file; confidence comes from successful target-specific libgcc builds and whichever GCC runtime tests exercise the exported helper symbol(s).
