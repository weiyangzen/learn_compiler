# Research: sources/gcc/gcc/testsuite/gcc.dg/Woverride-init-3.c

## Purpose
Test for warnings for overriding designated initializers: not warned for with -Wextra -Wno-override-init.  Bug 24010. This GCC C testsuite file targets the `Woverride-init-3.c` warning or diagnostic scenario. The file is primarily declarative and shapes analysis context for compile-time diagnostics. Its behavior is gated by `{ dg-options "-Wextra -Wno-override-init" }`.

## Important APIs/Data Structures
- Data structures: `struct s { int a; int b; int c; };`; `union u { char a; long long b; };`; `struct s s0 = { .a = 1, .b = 2, .a = 3, 4, 5 };`; `union u u0 = { .a = 1, .b = 2, .a = 3 };`.
- Key globals or file-scope declarations: `int a[5] = { [0] = 1, [1] = 2, [0] = 3, [2] = 4 };`.

## Control Flow
There is no runtime-oriented execution contract here; GCC's parser, folder, and warning passes are the real consumers of the file. The interesting behavior is whether compilation remains warning-clean under the encoded flags. Most probes are straight-line expressions or initializers designed to isolate one warning path at a time.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-Wextra -Wno-override-init" }`.

## Integration Points
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- The main maintenance risk is exact warning text or warning presence drift as GCC diagnostics evolve.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-Wextra -Wno-override-init" }`.
- Success is signaled by clean compilation under the encoded warning mode with no explicit positive diagnostic markers.
