# Research: sources/gcc/gcc/m2/mc-boot/Gwlists.h

## Purpose
wlists.def word lists module. In practice, this file contributes one narrow piece of the GNU Modula-2 bootstrap compiler or runtime rather than standing alone.

## Important APIs/Data Structures
Exports include `wlists_initList`, `wlists_killList`, `wlists_putItemIntoList`, `wlists_getItemFromList`, `wlists_getIndexOfList`, `wlists_noOfItemsInList`, `wlists_includeItemIntoList`, `wlists_removeItemFromList`, `wlists_replaceItemInList`, `wlists_isItemInList`. Key data-shape declarations include `typedef void (*PROC_t) (void);`; `typedef struct { PROC_t proc; } PROC;`; `typedef void *wlists_wlist;`.

## Control Flow
The header does not execute logic by itself. Its control-flow role is to define the callable surface and data types that other bootstrap translation units follow at runtime.

## Dependencies
C/C++ dependencies are visible through `config.h`, `system.h`, `stdbool.h`, `GSYSTEM.h`. The closest companion interface/implementation is `sources/gcc/gcc/m2/mc-boot/Gwlists.cc`.

## Integration Points
Integration is primarily through generated module linkage: peers include or import this file's declarations and call into them during bootstrap compilation.

## Risks
The main risk is interface drift: these generated declarations must remain consistent with their Modula-2 sources and any companion bootstrap C/C++ implementation.

## Test/Build Signals
The file is generated, so a successful build depends on the mc bootstrap generator and the checked-in generated artifact staying in sync. There are no self-contained tests in this file; the strongest local signal is whether downstream modules compile cleanly against the declared interface. Build sensitivity is visible through headers such as `config.h`, `system.h`, `stdbool.h`, `GSYSTEM.h`.
