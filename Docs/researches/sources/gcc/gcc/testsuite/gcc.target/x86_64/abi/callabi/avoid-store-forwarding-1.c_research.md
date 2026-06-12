# Research: sources/gcc/gcc/testsuite/gcc.target/x86_64/abi/callabi/avoid-store-forwarding-1.c

## Purpose
- Exercises compiler-side x86_64 ABI code generation around store-forwarding avoidance, using union aliasing patterns that should or should not trigger load/store reordering.

## Important APIs/Data Structures
- The central data structures are the small unions (`DataUnion`, `DataUnion1`, `DataUnion2`) that create potentially overlapping byte writes and wider reads.
- Notable entry points in this file: `ssll_1`, `ssll_2`, `ssll_3`.

## Control Flow
- Each small function stores one byte through a union alias and immediately reads a wider overlapping member. The real check happens after compilation through DejaGnu assembler or RTL scan directives.

## Dependencies
- Build/run behavior is governed by embedded DejaGnu directives: /* { dg-do compile } */; /* { dg-options "-O2 -favoid-store-forwarding" } */; /* { dg-final { scan-assembler-times {movq\t\(%[a-z]{3}\), %[a-z]{3}\n(\tmovl\t%[a-z]{3}, %[a-z]{3}\n)?\tmovb\t%[a-z]{3}, (\d+)?\(%[a-z]{3}\)} 2 } } */.

## Integration Points
- This file integrates with DejaGnu as either a compile-only or run-time regression. In multi-file cases the `dg-additional-sources` directives define the link-time composition explicitly.

## Risks
- The scan patterns depend on backend instruction ordering and dump wording, so harmless codegen refactors could require test updates even if the optimization intent remains satisfied.

## Test/Build Signals
- Embedded DejaGnu directives define the build signal: /* { dg-do compile } */; /* { dg-options "-O2 -favoid-store-forwarding" } */; /* { dg-final { scan-assembler-times {movq\t\(%[a-z]{3}\), %[a-z]{3}\n(\tmovl\t%[a-z]{3}, %[a-z]{3}\n)?\tmovb\t%[a-z]{3}, (\d+)?\(%[a-z]{3}\)} 2 } } */.
