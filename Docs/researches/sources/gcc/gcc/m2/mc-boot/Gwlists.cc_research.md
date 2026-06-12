# Research: sources/gcc/gcc/m2/mc-boot/Gwlists.cc

## Purpose
wlists.mod word lists module. In practice, this file contributes one narrow piece of the GNU Modula-2 bootstrap compiler or runtime rather than standing alone.

## Important APIs/Data Structures
Exports include `wlists_initList`, `wlists_killList`, `wlists_putItemIntoList`, `wlists_getItemFromList`, `wlists_getIndexOfList`, `wlists_noOfItemsInList`, `wlists_includeItemIntoList`, `wlists_removeItemFromList`, `wlists_replaceItemInList`, `wlists_isItemInList`. Notable internal helpers include `removeItem`. Key data-shape declarations include `typedef void (*PROC_t) (void);`; `typedef struct { PROC_t proc; } PROC;`; `typedef struct wlists_performOperation_p wlists_performOperation;`.

## Control Flow
The list implementation is imperative and array-backed. Most operations validate indexes, append or replace elements in-place, scan linearly for membership, and optionally invoke a callback across each stored word.

## Dependencies
C/C++ dependencies are visible through `config.h`, `system.h`, `stdbool.h`, `GStorage.h`, `Gwlists.h`. The closest companion interface/implementation is `sources/gcc/gcc/m2/mc-boot/Gwlists.h`.

## Integration Points
Integration is primarily through generated module linkage: peers include or import this file's declarations and call into them during bootstrap compilation.

## Risks
The main risk is interface drift: these generated declarations must remain consistent with their Modula-2 sources and any companion bootstrap C/C++ implementation.

## Test/Build Signals
The file is generated, so a successful build depends on the mc bootstrap generator and the checked-in generated artifact staying in sync. There are no inline tests here; practical validation comes from building the GNU Modula-2 bootstrap toolchain and exercising the compiler passes or runtime wrappers that call into this unit. Build sensitivity is visible through headers such as `config.h`, `system.h`, `stdbool.h`, `GStorage.h`, `Gwlists.h`.
