# Research: sources/gcc/libgcc/config/v850/lib1funcs.S

## Purpose
This is the main V850 libgcc assembly bundle. It supplies arithmetic helpers, compiler-generated save/restore thunks, interrupt entry/exit helpers, call-table variants, and a small set of 64-bit operations that older or smaller V850 cores cannot inline efficiently.

## Important APIs/Data Structures
The exported symbols fall into several families: arithmetic helpers such as `___mulsi3`, `___udivsi3`, `___divsi3`, `___umodsi3`, `___modsi3`, `___negdi2`, `___cmpdi2`, `___ucmpdi2`, and `___muldi3`; prologue/epilogue helpers such as `__save_r2_r29`, `__return_r2_r29`, up through the `r31`-saving variants; interrupt helpers such as `__save_interrupt`, `__return_interrupt`, `__save_all_interrupt`, and `__restore_all_interrupt`; and `__callt_*` entry points that encode call-table offsets for V850E-class processors. The main "data structures" are implicit stack layouts and call-table records rather than C structs.

## Control Flow
The file is partitioned almost entirely by preprocessor symbols such as `L_mulsi3`, `L_save_20`, `L_callt_save_r2_r29`, and CPU model macros like `__v850__`, `__v850e__`, and `__EP__`. Arithmetic routines either use longhand shift/multiply/divide sequences on base V850 cores or specialized instructions (`mul`, `div`, `divu`, `prepare`, `dispose`, `callt`) on newer cores.

The save/return thunks follow a regular pattern: allocate stack space, store a fixed register set in ABI-defined order, jump back through `r10`, and later restore the same layout before returning via `r31` or `reti`. The interrupt and call-table sections extend that pattern to preserve `ep`, `gp`, control-transfer state, or call-table metadata, while the final 64-bit section implements sign/compare/multiply operations across register pairs.

## Dependencies
The code depends on the V850 instruction set, ABI register conventions, and assembler support for pseudo-ops such as `.call_table_text`, `.call_table_data`, `prepare`, and `dispose`. It also assumes linker-visible symbols like `__ep` and `__gp` for interrupt restoration.

## Integration Points
GCC's V850 backend can emit calls to these helpers whenever a selected `L_*` symbol is built into libgcc. The save/restore thunks are especially tightly coupled to compiler-generated prologues and epilogues, and the `__callt_*` records integrate with V850 call-table dispatch on processors that support `callt`.

## Risks
This file has a very large configuration matrix, so ABI drift is the main risk: register order, stack slot count, and special-register handling must remain exactly aligned with the backend's expectations. Interrupt paths are also brittle because they manipulate machine state directly and assume particular pre-save work has already happened.

## Test/Build Signals
The build system assembles only the sections enabled by `L_*` macros, so successful assembly across the expected CPU/ABI combinations is a key signal. There are no file-local tests; correctness is implied by backend integration, selective symbol emission, and the consistent save/restore pattern repeated across many entry points.
