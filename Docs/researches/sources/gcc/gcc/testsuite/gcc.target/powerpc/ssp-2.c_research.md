# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/ssp-2.c

## Purpose
This file is a compile-time stack-protector regression test for the PowerPC backend. It does not validate runtime behavior; instead it forces a specific stack-guard configuration and asks DejaGnu to confirm that the generated assembly references the expected guard symbol or guard address form.

## Important APIs/Data Structures
The important interfaces are the PowerPC stack-protector command-line options embedded in the `dg-options` directive and the `scan-assembler` expectation in the `dg-final` directive. The only C symbol in the file is the empty function `f`, which exists solely to make GCC emit a protected function body that the testsuite can inspect.

## Control Flow
There is effectively no runtime control flow beyond the empty `f` function. The real test flow happens in DejaGnu: compile the file with the requested stack-protector options, then scan the resulting assembly for the required guard access pattern.

## Dependencies
This file has no header dependencies. Its real dependency surface is the GCC PowerPC backend honoring `-fstack-protector-all` together with the TLS guard configuration flags, plus DejaGnu support for the final assembler scan.

## Integration Points
For the stack-protector cases, integration is with DejaGnu’s post-build assembler scanning rather than runtime execution.

## Risks
The assembler scan is intentionally brittle to backend syntax changes: a harmless formatting or relocation change could fail the test even if stack protection still works.

## Test/Build Signals
`dg-do compile` marks this as a compile-only regression test. Key build options are: /* { dg-options "-O2 -fstack-protector-all -mstack-protector-guard=tls -mstack-protector-guard-reg=r18 -mstack-protector-guard-offset=0x3038" } */. Post-build validation is also encoded in DejaGnu directives: /* { dg-final { scan-assembler {\m12344\(r?18\)} } } */.
