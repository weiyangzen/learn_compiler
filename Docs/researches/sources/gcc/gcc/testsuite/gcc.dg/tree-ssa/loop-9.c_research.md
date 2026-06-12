# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/loop-9.c

## Purpose
This test exercises GCC tree-SSA loop canonicalization and unrolling behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. The expected proof point is the presence or absence of assembler-times: lea\\t (0x) in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: foo(int *p).

## Control Flow
The file defines 1 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 1 loop construct(s), 0 explicit conditional(s), 0 return site(s), 0 goto edge(s), and 0 switch statement(s). Observable side effects are anchored through calls such as foo, which prevents the optimizer from deleting the scenario outright.

## Dependencies
Optimization/test flags are driven by -O1.

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. Primary harness assertions include assembler-times: lea\\t (0x). Embedded comments narrow the expected optimizer contract, for example: Without TARGET_MEM_REFs, dom creates code like i1 = 4 i; (p + i1) = i; (p + i1 + 4) = i causing us to have unnecessary multiplication by 4 in the result..

## Risks
Assembler-count expectations are brittle across back ends, which is why several files carry target-specific exceptions. Developer notes also signal fragility around Without TARGET_MEM_REFs, dom creates code like i1 = 4 i; (p + i1) = i; (p + i1 + 4) = i causing us to have unnecessary multiplication by 4 in the result..

## Test/Build Signals
Build mode: compile. Compiler configuration: -O1. Verification signals: assembler-times: lea\\t (0x).
