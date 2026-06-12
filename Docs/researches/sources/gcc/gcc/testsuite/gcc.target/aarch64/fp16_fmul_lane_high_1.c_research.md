# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/fp16_fmul_lane_high_1.c

## Purpose
Checks AArch64 FP16/AdvSIMD intrinsic lowering, lane-selection validation, or half-precision conversion behavior so the backend emits the expected instructions or diagnostics for ACLE interfaces. Top intent comments: none. Declared DejaGnu modes: compile }.

## Important APIs/data structures
AArch64-specific API/instruction vocabulary visible in the source: lane.

## Control flow
The file is compile-oriented: one or more small wrappers are emitted specifically to make GCC choose a particular instruction, symbol shape, or attribute expansion that DejaGnu can inspect afterward. The file contains 0 explicit return statement(s).

## Dependencies
Direct includes: "fp16_fmul_lane_high.h". Required effective targets: none. IFUNC harness requirements: none. Additional compiler/target options: -march=armv8.2-a+fp16fml. Additional source directives: none. Local include dependencies or helper fragments: sources/gcc/gcc/testsuite/gcc.target/aarch64/fp16_fmul_lane_high.h. The surrounding dependency model is GCC's DejaGnu testsuite: target predicates, scan directives, ACLE headers, and occasional common support headers do most of the integration work.

## Integration points
The file plugs into the GCC testsuite through DejaGnu directives that choose compile/assemble/run mode, gate on AArch64 feature availability, and then assert one of three outcomes: exact diagnostics, exact symbol/assembler fragments, or clean runtime completion. Harness modes: compile }. Skip/xfail conditions: none. Key `dg-final` scans: fmlal2\\tv\[0-9\]+\.2s, v\[0-9\]+\.2h, v\[0-9\]+\.h\\\[0\\\], fmlsl2\\tv\[0-9\]+\.2s, v\[0-9\]+\.2h, v\[0-9\]+\.h\\\[0\\\], fmlal2\\tv\[0-9\]+\.2s, v\[0-9\]+\.2h, v\[0-9\]+\.h\\\[6\\\], fmlsl2\\tv\[0-9\]+\.2s, v\[0-9\]+\.2h, v\[0-9\]+\.h\\\[6\\\], fmlal2\\tv\[0-9\]+\.4s, v\[0-9\]+\.4h, v\[0-9\]+\.h\\\[1\\\], fmlsl2\\tv\[0-9\]+\.4s, v\[0-9\]+\.4h, v\[0-9\]+\.h\\\[1\\\], and 2 more. Expected diagnostics/messages: none.

## Risks
Assembler-string coupling is brittle: harmless instruction scheduling, register allocation, alias spelling, or pattern-format changes can fail the test even when user-visible behavior is still correct. ACLE type-system and intrinsic tests can age quickly as the architecture extensions evolve, especially when lane bounds, accepted conversions, or feature names are revised.

## Test/build signals
Primary harness mode: compile }. Effective-target gates: none. IFUNC requirements: none. Extra build flags: -march=armv8.2-a+fp16fml. The file contains 8 `dg-final` postconditions, 0 warning directives, 0 error directives, and 0 message directives. Success is signaled by the requested compile/assemble/run stage completing and then matching any follow-up assembler, dump, or diagnostic expectations without unexpected failures.
