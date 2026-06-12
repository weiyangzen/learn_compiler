# Research: sources/gcc/gcc/testsuite/gcc.dg/stack-check-4.c

## Purpose
On targets where the call instruction is an implicit probe of *sp, we elide stack probes as long as the size of the local stack is less than PROBE_INTERVAL.  But if the caller were to transform a tail call into a direct jump we do not have that implicit probe.  This normally isn't a problem as the caller must not have a local frame for that optimization to apply.  However, a sufficiently smart compiler could realize that the caller's local stack need not be torn down and thus could transform a call into a jump if the target is a noreturn function, even if the caller has a local frame.  To guard against that, targets that depend on *sp being probed by the call itself must emit a probe if the target function is a noreturn function, even if they just allocate a small amount of stack space.  Rather than try to parse RTL or assembly code, we instead require the prologue code to emit information into the dump file that we can scan for.   We scan for both the positive and negative cases. Verifies stack-clash protection probing decisions using dump scans or carefully-shaped frame examples.

## Important APIs/Data Structures
Defined functions: foo2.

## Control Flow
Control flow exists only to shape compiler, assembler, or linker behavior; the test signal comes from diagnostics, dumps, or link-time properties rather than an end-to-end runtime result. The visible shape includes loop constructs (1 while).

## Dependencies
Target or harness constraints are encoded through directives such as /* { dg-require-effective-target supports_stack_clash_protection } */.

## Integration Points
Integration with the testsuite includes a post-build phase where `dg-final` checks compiler dumps or harness-produced execution results.

## Risks
Probe-placement mistakes are high impact because they weaken stack-clash protection while often escaping small-frame smoke tests.

## Test/Build Signals
dg-do expects `compile`. Key options: `-O2 -fstack-clash-protection -fdump-rtl-pro_and_epilogue -fno-optimize-sibling-calls -fno-shrink-wrap`. Observed test signals include `scan-rtl-dump`, `scan-rtl-dump-times`. Target-support filters or skip/xfail rules are active for this case.
