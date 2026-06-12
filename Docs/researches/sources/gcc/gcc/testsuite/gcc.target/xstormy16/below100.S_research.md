# Research: sources/gcc/gcc/testsuite/gcc.target/xstormy16/below100.S

## Purpose
- Supplies the xstormy16 startup/runtime object used by the low-memory __BELOW100__ tests.

## Important APIs/Data Structures
- Locally defined macros/constants include `BCD`, `BCD4`, `BCD6`, `RAM_SIZE`, `ROM_SIZE`, `VRAM_SIZE`, `VRAM_ROW`, `VRAM_COLUMN`.

## Control Flow
- The reset entry sets up stack, clears .bss, copies .data from ROM, runs init hooks, calls main, and then routes exit back through the startup flow.
- The later chip-information section encodes linker-visible device metadata expected by the xstormy16 environment.

## Dependencies
- This assembly startup depends on linker-provided symbols such as __stack, __bss_start, __bss_end, __data_start, __data_end, and __rdata.
- The low-memory C tests reference the resulting object as below100.o via file-local dg-options.

## Integration Points
- Acts as the support object for the __BELOW100__ and SFR execution tests in the same directory tree.
- Provides enough runtime scaffolding that those tiny C files can be linked and executed without the normal start files.

## Risks
- It is tightly coupled to the linker script and memory map expected by the tests, so symbol or section changes can break many files at once.
- Because it is handwritten startup code, even small calling-convention or section-placement mistakes would produce opaque failures.

## Test/Build Signals
- Build behavior is the primary signal for this file.
