# Research: sources/gcc/gcc/testsuite/gcc.dg/Wstrict-aliasing-bogus-vla-1.c

## Purpose
PR 41673: bogus -Wstrict-aliasing warning from VLA dereference. This GCC C testsuite file targets the `Wstrict-aliasing-bogus-vla-1.c` warning or diagnostic scenario. The translation unit exposes 1 top-level function definition that create the warning trigger. Its behavior is gated by `{ dg-options "-std=gnu99 -O2 -Wall" }`.

## Important APIs/Data Structures
- Functions: `int main(int argc, char *argv[])`.
- Compiler builtins under test: `__builtin_memcpy`.

## Control Flow
Top-level control flow is carried by `main`. The interesting behavior is whether compilation remains warning-clean under the encoded flags. Most probes are straight-line expressions or initializers designed to isolate one warning path at a time.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-std=gnu99 -O2 -Wall" }`.
- The testcase depends on GCC builtin semantics, object-size inference, or optimization-time folding rather than linked library behavior.

## Integration Points
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- Small optimizer changes can invalidate the scenario because the warning depends on constant folding, alias reasoning, or builtin expansion details.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-std=gnu99 -O2 -Wall" }`.
- Success is signaled by clean compilation under the encoded warning mode with no explicit positive diagnostic markers.
