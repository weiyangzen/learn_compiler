# Research: sources/gcc/gcc/testsuite/gcc.target/vax/peephole2-le-cmpzvsi.c

## Purpose
This compile-only VAX peephole2 test checks that GCC can fold the pattern around `le_cmpzvsi` into a cc-producing instruction sequence for a signed less-or-equal condition, avoiding an extra compare after the key `cmpzvsi`-style operation. The test is aimed at the later RTL peephole pass rather than the earlier compare-elimination pass.

## Important APIs/Data Structures
The file defines `le_cmpzvsi` plus local data carriers such as uint_t, int_t. It enables `-fdump-rtl-peephole2 -dp`, then scans for peephole splitting and for VAX instruction patterns like `subb3`, `cmpzv`, `jgtr`, `movl`, `ret`, `branch_ccnz` that expose usable condition codes.

## Control Flow
The function computes a value through a builtin or bit-operation sequence, then branches and chooses between a direct result and an adjusted alternative. During RTL peephole2, GCC is expected to reframe the sequence so the producer itself sets the condition codes consumed by the branch.

## Dependencies
The dependency surface is limited to the GCC test harness, the VAX backend, and any builtin used inside the function body. DejaGnu directives in the file are `/* { dg-do compile } */`, `/* { dg-options "-fdump-rtl-peephole2 -dp" } */`, `/* { dg-skip-if "code quality test" { *-*-* } { "-O0" "-O1" } { "" } } */`, `/* { dg-final { scan-rtl-dump-times "Splitting with gen_peephole2" 1 "peephole2" } } */`, `/* { dg-final { scan-assembler-not "\t(bit|cmp|tst)\[bwl\] " } } */`, `/* { dg-final { scan-assembler "cmpzv\[^ \]*_ccnz(/\[0-9\]+)?\n" } } */`, `/* { dg-final { scan-assembler "branch_ccnz\n" } } */`.

## Integration Points
These tests complement the `cmpelim-*` coverage by validating the target-specific peephole rules that recognize post-reload patterns and convert them into VAX `branch_cc*` usage. Variants that use `ctz`, `ffs`, `cmpv`, or `cmpzv` also exercise mapping from GCC builtins and bit-field comparisons into VAX bit-manipulation instructions.

## Risks
Because the expected change happens in peephole2, the test depends on exact RTL shape after earlier optimizations and on stable pattern names in the VAX machine description. Small scheduling, reload, or canonicalization changes can alter the number of peephole splits or the branch polarity and invalidate the regexes.

## Test/Build Signals
The file passes when the peephole2 dump reports the expected `gen_peephole2` activity and the generated assembly matches the fused VAX form while disallowing standalone compare/test instructions. The embedded checks are: /* { dg-final { scan-rtl-dump-times "Splitting with gen_peephole2" 1 "peephole2" } } */; /* { dg-final { scan-assembler-not "\t(bit|cmp|tst)\[bwl\] " } } */; /* { dg-final { scan-assembler "cmpzv\[^ \]*_ccnz(/\[0-9\]+)?\n" } } */; /* { dg-final { scan-assembler "branch_ccnz\n" } } */.
