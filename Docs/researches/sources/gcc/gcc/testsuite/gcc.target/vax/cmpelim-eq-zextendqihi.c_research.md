# Research: sources/gcc/gcc/testsuite/gcc.target/vax/cmpelim-eq-zextendqihi.c

## Purpose
This VAX backend code-quality test checks that the `zextendqihi` operation can set condition codes directly so GCC can eliminate a redundant compare before a `equality-to-zero` branch.

## Important APIs/Data Structures
Functions under test: `eq_zextendqihi`. Target intrinsics/macros: `_attribute__()`, `_ccz()`. Notable typedefs/data layouts: `typedef unsigned int __attribute__ ((mode (HI))) int_t;`, `typedef unsigned int __attribute__ ((mode (QI))) short_t;`. State carriers/global data: `*w = v;`, `*w = v + 2;`.

## Control Flow
`eq_zextendqihi` performs the named arithmetic/logical/data-movement operation, immediately branches on the resulting value (`== 0` for `cmpelim-eq-*`, `<= 0` for `cmpelim-le-*`), and returns or stores either the original value or a simple adjusted result. The branch structure is intentionally minimal so the backend can reuse condition codes from the producing instruction and delete the separate compare in RTL `cmpelim`.

## Dependencies
Key compiler options: `-fdump-rtl-cmpelim -dp`. Harness skips/guards: `code quality test`.

## Integration Points
Harness mode: `compile `. Integration point: the test couples middle-end compare elimination (`-fdump-rtl-cmpelim`) with the VAX machine description patterns that advertise condition-code-setting forms such as `*_ccz` or `*_ccnz`.

## Risks
A change in RTL dump wording, machine pattern names, or acceptable compare-elimination strategy can fail the test even if generated code remains correct.

## Test/Build Signals
RTL dump `cmpelim` must match `deleting insn with uid` 1 time(s). Assembly must not contain `\t(bit|cmpz?|tst). `. Assembly must contain `zero_extendqihi\[^ \]*_ccz(/\[0-9\]+)?\n`. Assembly must contain `branch_ccz\n`. Primary build flags: `-fdump-rtl-cmpelim -dp`.
