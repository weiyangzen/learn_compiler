# Research: sources/gcc/gcc/testsuite/gcc.target/i386/shift-v16qi-4.c

## Purpose
This small compile-only test checks how GCC lowers arithmetic right shift of a signed 16-byte vector when GFNI and AVX-512VL/BW/F are enabled. The expected lowering uses `vpcmpgtb`.

## Important APIs/Data Structures
The main type is `v16qi`, a 16-byte vector of `char`. The only API surface is `foo(v16qi a) { return a >> 7; }`.

## Control Flow
There is no runtime control flow. The source defines one expression whose code generation matters: shifting each signed byte right by seven bits. GCC is expected to lower sign extraction through a byte compare pattern rather than some other expansion. The `dg-final` directive requires one `vpcmpgtb`.

## Dependencies
This is standalone code dependent only on GCC's vector operation lowering for x86.

## Integration Points
It contributes a focused backend regression check for vector signed-byte shift lowering under a feature-rich target.

## Risks
The test is narrow and instruction-specific. A legitimate alternative lowering could fail the assembler scan even if semantics remain correct.

## Test/Build Signals
Success is a clean compile with the given options and exactly one `vpcmpgtb` in assembly.
