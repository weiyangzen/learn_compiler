# Research: sources/gcc/gcc/testsuite/gcc.dg/ssp-4.c

## Purpose
Checks stack-protector instrumentation, including runtime failure interception and optimizer interactions.

## Important APIs/Data Structures
Defined functions: buffer_copy. Named aggregates struct ctx; typedefs uint32_t. Key compiler/runtime entry points include __builtin_memcpy. Relevant file-scope state includes typedef unsigned int uint32_t.

## Control Flow
Control flow exists only to shape compiler, assembler, or linker behavior; the test signal comes from diagnostics, dumps, or link-time properties rather than an end-to-end runtime result.

## Dependencies
Target or harness constraints are encoded through directives such as /* { dg-require-effective-target fstack_protector } */.

## Integration Points
Integration is through standard DejaGnu compile/link/run expectations attached directly to this source.

## Risks
A stack-protector regression can either miss a real smash or trigger the failure hook at the wrong time.

## Test/Build Signals
dg-do expects `assemble`. Key options: `-fstack-protector-strong -O1 -frename-registers`. Target-support filters or skip/xfail rules are active for this case.
