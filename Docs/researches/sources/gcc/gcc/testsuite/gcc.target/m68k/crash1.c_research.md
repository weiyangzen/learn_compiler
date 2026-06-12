# Research: sources/gcc/gcc/testsuite/gcc.target/m68k/crash1.c

## Purpose
This file is a reduced m68k ICE reproducer for a bug described as a forgotten auto-increment. It exists solely to ensure GCC no longer crashes when compiling this register-heavy loop nest.

## Important APIs/Data Structures
The file declares a global register variable `current` bound to `%a2`, a large `kernel_stat` struct with 64-bit counters and a 256-element IRQ array, and external `per_cpu__kstat` plus variadic `seq_printf`. Function `show_stat` accumulates fields from the struct and iterates over the IRQ table.

## Control Flow
`show_stat` initializes accumulator variables, runs an outer loop once, updates totals from `per_cpu__kstat`, runs an inner 256-iteration loop summing interrupt counts, prints the totals, prints the sum, and then iterates again to print indices `0..255`. The nested loops and register pressure are the core stressors.

## Dependencies
The file has no header includes and is compile-only. It is built with `-Os -fomit-frame-pointer`, a combination that historically triggered the crash.

## Integration Points
This regression targets m68k register allocation and addressing-mode handling in optimized code. The explicit register variable and repeated struct field accesses help reproduce the original backend failure mode.

## Risks
Because the file is a historical crash reproducer, its structure may look arbitrary to maintainers. It also checks only for non-crashing compilation, so silent miscompiles are outside its scope.

## Test/Build Signals
The only signal is successful compilation without an internal compiler error. There are no runtime checks or assembler pattern assertions.
