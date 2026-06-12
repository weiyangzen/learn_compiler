# Research: sources/gcc/gcc/testsuite/gcc.dg/stack-check-6a.c

## Purpose
The goal here is to verify that increasing the size of the guard allows elimination of all probing on the relevant targets. Verifies stack-clash protection probing decisions using dump scans or carefully-shaped frame examples.

## Important APIs/Data Structures
Headers pulled in: stack-check-6.c.

## Control Flow
Control flow exists only to shape compiler, assembler, or linker behavior; the test signal comes from diagnostics, dumps, or link-time properties rather than an end-to-end runtime result.

## Dependencies
Direct textual dependencies are stack-check-6.c. Target or harness constraints are encoded through directives such as /* { dg-require-effective-target supports_stack_clash_protection  } */; /* { dg-skip-if "" { *-*-* } { "-fstack-protector*" } { "" } } */; /* { dg-skip-if "" { riscv*-*-* aarch64*-*-* } } */.

## Integration Points
Integration with the testsuite includes a post-build phase where `dg-final` checks compiler dumps or harness-produced execution results.

## Risks
Probe-placement mistakes are high impact because they weaken stack-clash protection while often escaping small-frame smoke tests.

## Test/Build Signals
dg-do expects `compile`. Key options: `-O2 -fstack-clash-protection -fdump-rtl-pro_and_epilogue -fno-optimize-sibling-calls --param stack-clash-protection-probe-interval=12 --param stack-clash-protection-guard-size=16`. Observed test signals include `scan-rtl-dump`, `scan-rtl-dump-times`. Target-support filters or skip/xfail rules are active for this case.
