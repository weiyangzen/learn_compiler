# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/fmv_priority1.c

## Purpose
Exercises function multiversioning priority handling on AArch64, either by proving the generated resolver chooses the highest-priority implementation as feature bits accumulate or by checking that inconsistent priority annotations are diagnosed. Top intent comments: This test has a FMV function set with one version per feature we support. Each version is turned on incrementally and the generated resolver is checked to show the correct version is chosen., The resolver does actually take arguments, but ignores them and uses __aarch64_cpu_features global instead to establish what features are present., Initialize the CPU features, so the resolver doesn't try fetch it.. Declared DejaGnu modes: run { target { aarch64_asm_sme2_ok } } }.

## Important APIs/data structures
Functions/call targets: main. Preprocessor macros/constants: setCPUFeature. AArch64-specific API/instruction vocabulary visible in the source: ifunc, resolver, frint, memtag, asm.

## Control flow
Execution is self-checking: `main`-style entry points seed inputs, call the target function or mutate the targeted state, and return nonzero or invoke abort-style failure paths when the backend or runtime behavior is wrong. Visible structured control includes 46 `if` branch(es). The file contains 47 explicit return statement(s).

## Dependencies
Direct includes: <sys/auxv.h>, "../../../common/config/aarch64/cpuinfo.h", "fmv_priority.in". Required effective targets: none. IFUNC harness requirements:  }. Additional compiler/target options: -O0 -march=armv8-a. Additional source directives: none. Local include dependencies or helper fragments: sources/gcc/gcc/testsuite/gcc.target/aarch64/../../../common/config/aarch64/cpuinfo.h, sources/gcc/gcc/testsuite/gcc.target/aarch64/fmv_priority.in. The surrounding dependency model is GCC's DejaGnu testsuite: target predicates, scan directives, ACLE headers, and occasional common support headers do most of the integration work.

## Integration points
The file plugs into the GCC testsuite through DejaGnu directives that choose compile/assemble/run mode, gate on AArch64 feature availability, and then assert one of three outcomes: exact diagnostics, exact symbol/assembler fragments, or clean runtime completion. Harness modes: run { target { aarch64_asm_sme2_ok } } }. Skip/xfail conditions: none. Key `dg-final` scans: none. Expected diagnostics/messages: none.

## Risks
Function multiversioning and IFUNC coverage is ABI-sensitive; resolver naming, symbol typing, and feature-priority policy changes can invalidate the assumptions encoded here.

## Test/build signals
Primary harness mode: run { target { aarch64_asm_sme2_ok } } }. Effective-target gates: none. IFUNC requirements:  }. Extra build flags: -O0 -march=armv8-a. The file contains 0 `dg-final` postconditions, 0 warning directives, 0 error directives, and 0 message directives. Success is signaled by the requested compile/assemble/run stage completing and then matching any follow-up assembler, dump, or diagnostic expectations without unexpected failures.
