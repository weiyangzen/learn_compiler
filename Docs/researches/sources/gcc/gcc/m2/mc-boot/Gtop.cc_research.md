# Research: sources/gcc/gcc/m2/mc-boot/Gtop.cc

## Purpose
top.mod main top level program module for mc. In practice, this file contributes one narrow piece of the GNU Modula-2 bootstrap compiler or runtime rather than standing alone.

## Important APIs/Data Structures
Exports include `_M2_top_init`, `_M2_top_fini`. Notable internal helpers include `wrapRemoveFiles`, `init`. Key data-shape declarations include `typedef void (*PROC_t) (void);`; `typedef struct { PROC_t proc; } PROC;`.

## Control Flow
The translation unit primarily wires module lifecycle hooks. Its local initializer reads command-line options, invokes the compiler driver on the selected input, registers fragment cleanup with `atexit`, and leaves actual pass execution to imported modules.

## Dependencies
C/C++ dependencies are visible through `config.h`, `system.h`, `stdbool.h`, `GmcOptions.h`, `GmcComp.h`, `GM2RTS.h`, `GmcStream.h`, `Glibc.h`.

## Integration Points
It connects command-line setup, preprocessing, or file discovery to the rest of the bootstrap compiler pipeline.

## Risks
File-path handling is sensitive to extensions and search-order rules, so small changes can alter which source or definition module is discovered.

## Test/Build Signals
The file is generated, so a successful build depends on the mc bootstrap generator and the checked-in generated artifact staying in sync. There are no inline tests here; practical validation comes from building the GNU Modula-2 bootstrap toolchain and exercising the compiler passes or runtime wrappers that call into this unit. Build sensitivity is visible through headers such as `config.h`, `system.h`, `stdbool.h`, `GmcOptions.h`, `GmcComp.h`, `GM2RTS.h`.
