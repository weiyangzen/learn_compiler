# Research: sources/gcc/gcc/testsuite/gcc.dg/stack-check-3.c

## Purpose
The goal here is to ensure that dynamic allocations via vlas or alloca calls receive probing.  Scanning the RTL or assembly code seems like insanity here as does checking for particular allocation sizes and probe offsets.  For now we just verify that there's an allocation + probe loop and residual allocation + probe for f?. Verifies stack-clash protection probing decisions using dump scans or carefully-shaped frame examples.

## Important APIs/Data Structures
Key compiler/runtime entry points include __builtin_alloca.

## Control Flow
Control flow exists only to shape compiler, assembler, or linker behavior; the test signal comes from diagnostics, dumps, or link-time properties rather than an end-to-end runtime result.

## Dependencies
Target or harness constraints are encoded through directives such as /* { dg-require-effective-target supports_stack_clash_protection } */.

## Integration Points
Integration with the testsuite includes a post-build phase where `dg-final` checks compiler dumps or harness-produced execution results.

## Risks
Probe-placement mistakes are high impact because they weaken stack-clash protection while often escaping small-frame smoke tests.

## Test/Build Signals
dg-do expects `compile`. Key options: `-O2 -fstack-clash-protection -fdump-rtl-expand -fno-optimize-sibling-calls --param stack-clash-protection-probe-interval=12 --param stack-clash-protection-guard-size=12`. Observed test signals include `scan-rtl-dump`, `scan-rtl-dump-times`. Target-support filters or skip/xfail rules are active for this case.
