# Research: sources/gcc/gcc/testsuite/gcc.dg/stack-check-2.c

## Purpose
The goal here is to ensure that we never consider a call to a noreturn function as a potential tail call.  Right now GCC discovers potential tail calls by looking at the predecessors of the exit block.  A call to a non-return function has no successors and thus can never match that first filter.  But that could change one day and we want to catch it.  The problem is the compiler could potentially optimize a tail call to a nonreturn function, even if the caller has a frame.  That breaks the assumption that calls probe *sp when saving the return address that some targets depend on to elide stack probes. Verifies stack-clash protection probing decisions using dump scans or carefully-shaped frame examples.

## Important APIs/Data Structures
Defined functions: test_direct_1, test_direct_2, test_indirect_1, test_indirect_2, test_indirect_casted_1, test_indirect_casted_2. Relevant file-scope state includes typedef void (*pvfn)() __attribute__ ((noreturn)).

## Control Flow
Control flow exists only to shape compiler, assembler, or linker behavior; the test signal comes from diagnostics, dumps, or link-time properties rather than an end-to-end runtime result.

## Dependencies
Target or harness constraints are encoded through directives such as /* { dg-require-effective-target supports_stack_clash_protection } */.

## Integration Points
Integration with the testsuite includes a post-build phase where `dg-final` checks compiler dumps or harness-produced execution results.

## Risks
Probe-placement mistakes are high impact because they weaken stack-clash protection while often escaping small-frame smoke tests.

## Test/Build Signals
dg-do expects `compile`. Key options: `-O2 -fstack-clash-protection -fdump-tree-tailc -fdump-tree-optimized -fno-ipa-icf`. Observed test signals include `scan-tree-dump`. Target-support filters or skip/xfail rules are active for this case.
