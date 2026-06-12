# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/auto-init-2.c

## Purpose
This file is part of the `-ftrivial-auto-var-init` AArch64 regression set. It checks how zero or pattern initialization is emitted for automatic storage, with emphasis on padding, tail holes, complex scalars, arrays, unions, and aggregates depending on the specific file.

## Important APIs/Data Structures
Important local types/functions are `enum E {`; `enum E temp4;` and `foo`. The notable compiler interface is the `-ftrivial-auto-var-init=` option encoded in the DejaGnu directives. Locally visible functions: `foo`. Important local types: `enum E {`; `enum E temp4;`.

## Control Flow
Each file declares one or more automatic objects, uses them just enough to keep them live, and then relies on assembler or RTL-dump scans to prove how initialization was materialized. Some variants deliberately disable SRA so aggregate padding cannot be optimized away before the check point.

## Dependencies
Dependencies are the auto-init compiler option, sometimes `-fdump-rtl-expand` or `-fno-tree-sra`, and ordinary C aggregate semantics. No external headers are required for most variants.

## Integration Points
These files integrate with GCC's automatic variable initialization pass and the later RTL expansion of stack clears or fill patterns on AArch64. The padding variants are specifically guarding that holes are initialized, not just named fields.

## Risks
The tests are highly coupled to optimizer timing and dump formatting. Padding-related cases can fail if an optimization removes or scalarizes the aggregate before the intended observation point.

## Test/Build Signals
Execution mode: `/* { dg-do compile } */`. Target/options gates: `/* { dg-options "-O -ftrivial-auto-var-init=pattern -fdump-rtl-expand" } */`. Assembler/dump checks: `/* { dg-final { scan-rtl-dump-times "0xfe\\\]" 1 "expand" } } */`; `/* { dg-final { scan-rtl-dump-times "0xfffffffffffffefe" 1 "expand" } } */`; `/* { dg-final { scan-rtl-dump-times "0xfffffffffefefefe" 2 "expand" } } */`; `/* { dg-final { scan-rtl-dump-times "0xfefefefefefefefe" 3 "expand" } } */`.
