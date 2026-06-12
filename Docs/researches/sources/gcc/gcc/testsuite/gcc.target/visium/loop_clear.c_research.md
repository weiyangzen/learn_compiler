# Research: sources/gcc/gcc/testsuite/gcc.target/visium/loop_clear.c

## Purpose
This Visium loop regression checks whether a countdown store loop can avoid a redundant compare instruction. It documents a known compare-elimination limitation relative to the historical cc0 port.

## Important APIs/Data Structures
The file declares the external array `a[]` and defines `loop_clear(int i)`, which repeatedly stores zero into descending elements. No extra data structures are involved.

## Control Flow
The function loops while `i > 0`, writes `0` into `a[i]`, then decrements `i` as part of the store expression. That structure invites compare reuse between the loop exit check and the decrement path.

## Dependencies
Dependencies are the Visium backend, optimization with `-O`, and the DejaGnu directives `/* { dg-do compile } */`, `/* { dg-options "-O" } */`, `/* { dg-final { scan-assembler-times "cmp" 1 { xfail *-*-* } } } */`.

## Integration Points
The comment explicitly ties this test to pass ordering between compare elimination and the delay-branch (`dbr`) pass. That makes the file a useful breadcrumb for backend maintainers investigating loop-control regressions.

## Risks
The test is already marked with `xfail`, and the in-source FIXME explains why the redundant compare is still present. That means the file is half specification, half documentation of an open backend issue.

## Test/Build Signals
The acceptance criterion is a `scan-assembler-times` on `cmp`, currently expected to fail on some targets/configurations. The file's checks are: /* { dg-final { scan-assembler-times "cmp" 1 { xfail *-*-* } } } */.
