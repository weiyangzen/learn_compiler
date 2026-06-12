# Research: sources/gcc/gcc/testsuite/gcc.target/vax/cmpelim-lt-extendhisi.c

## Purpose
This compile-only VAX regression test checks that GCC's compare-elimination pass reuses condition codes produced by the `extendhisi` operation in `lt_extendhisi` for a signed less-than condition, instead of emitting a separate compare or test instruction. The file is specifically looking for the VAX pattern that fuses the arithmetic or bit-manipulation result with the subsequent branch.

## Important APIs/Data Structures
The main interface is `lt_extendhisi`, backed by local mode-annotated types such as int_t, short_t. DejaGnu directives enable `-fdump-rtl-cmpelim -dp`, and the final scanners look for instruction patterns like `cvtwl`, `jlss`, `addl2`, `extendhisi`, `branch_ccn` while banning standalone compare-style instructions.

## Control Flow
The function computes an intermediate result using `extendhisi`, then immediately branches on that result or on the same operand relation, and finally chooses between the unmodified value and a small adjusted fallback. That shape is intentional: it gives `cmpelim` a direct opportunity to delete the explicit compare in the RTL dump and leave a branch that consumes the producer's condition codes.

## Dependencies
The file has no external C-library dependencies; it depends on GCC's VAX backend, the RTL compare-elimination dump, and DejaGnu scan directives. Relevant test directives are `/* { dg-do compile } */`, `/* { dg-options "-fdump-rtl-cmpelim -dp" } */`, `/* { dg-skip-if "code quality test" { *-*-* } { "-O0" } { "" } } */`, `/* { dg-final { scan-rtl-dump-times "deleting insn with uid" 1 "cmpelim" } } */`, `/* { dg-final { scan-assembler-not "\t(bit|cmpz?|tst). " } } */`, `/* { dg-final { scan-assembler "extendhisi\[^ \]*_ccn(/\[0-9\]+)?\n" } } */`, `/* { dg-final { scan-assembler "branch_ccn\n" } } */`.

## Integration Points
This test sits in `gcc.target/vax` and exercises the handshake between generic RTL compare elimination and VAX machine descriptions that expose cc-producing forms such as `cvtwl`, `jlss`. Files that use bitfields or unions also touch VAX extract/insert patterns, so they cover both optimization and target-specific instruction selection.

## Risks
The test is sensitive to optimization level, instruction naming, and VAX condition-code semantics; several variants skip `-O0` or `-O1` because the transformation is not guaranteed there. Any backend rename, different branch polarity, or alternative legalization path could break the assembly regexes even if generated code is still correct.

## Test/Build Signals
Success requires the compile to finish, the `cmpelim` dump to report the expected number of deleted instructions, and the assembler output to match the requested fused producer/branch pair while `scan-assembler-not` rejects `bit`, `cmp`, `cmpz`, or `tst` forms. The concrete checks in this file are: /* { dg-final { scan-rtl-dump-times "deleting insn with uid" 1 "cmpelim" } } */; /* { dg-final { scan-assembler-not "\t(bit|cmpz?|tst). " } } */; /* { dg-final { scan-assembler "extendhisi\[^ \]*_ccn(/\[0-9\]+)?\n" } } */; /* { dg-final { scan-assembler "branch_ccn\n" } } */.
