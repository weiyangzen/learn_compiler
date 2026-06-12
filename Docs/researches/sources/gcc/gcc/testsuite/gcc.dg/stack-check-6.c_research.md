# Research: sources/gcc/gcc/testsuite/gcc.dg/stack-check-6.c

## Purpose
This is a leaf with a frame that is large enough to require probing with a residual allocation, but small enough to probe inline. Verifies stack-clash protection probing decisions using dump scans or carefully-shaped frame examples.

## Important APIs/Data Structures
Defined functions: f4, f5, f6, f7.

## Control Flow
Control flow exists only to shape compiler, assembler, or linker behavior; the test signal comes from diagnostics, dumps, or link-time properties rather than an end-to-end runtime result.

## Dependencies
Target or harness constraints are encoded through directives such as /* { dg-require-effective-target supports_stack_clash_protection } */; /* { dg-skip-if "" { *-*-* } { "-fstack-protector*" } { "" } } */.

## Integration Points
Within the provided subset this file is consumed by sources/gcc/gcc/testsuite/gcc.dg/stack-check-6a.c. Integration with the testsuite includes a post-build phase where `dg-final` checks compiler dumps or harness-produced execution results.

## Risks
Probe-placement mistakes are high impact because they weaken stack-clash protection while often escaping small-frame smoke tests.

## Test/Build Signals
dg-do expects `compile`. Key options: `-O2 -fstack-clash-protection -fdump-rtl-pro_and_epilogue -fno-optimize-sibling-calls --param stack-clash-protection-probe-interval=12 --param stack-clash-protection-guard-size=12`. Observed test signals include `scan-rtl-dump`, `scan-rtl-dump-times`. Target-support filters or skip/xfail rules are active for this case.
