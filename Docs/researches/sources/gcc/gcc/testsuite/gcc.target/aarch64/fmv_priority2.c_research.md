# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/fmv_priority2.c

## Purpose
Exercises function multiversioning priority handling on AArch64, either by proving the generated resolver chooses the highest-priority implementation as feature bits accumulate or by checking that inconsistent priority annotations are diagnosed. Top intent comments: Checks that the versions are in the correct order, Each of these lines checks 3 consecutive versions in the list with one overlap. Declared DejaGnu modes: compile }.

## Important APIs/data structures
AArch64-specific API/instruction vocabulary visible in the source: ifunc, frint, memtag.

## Control flow
The file is compile-oriented: one or more small wrappers are emitted specifically to make GCC choose a particular instruction, symbol shape, or attribute expansion that DejaGnu can inspect afterward. The file contains 0 explicit return statement(s).

## Dependencies
Direct includes: "fmv_priority.in". Required effective targets: none. IFUNC harness requirements:  }. Additional compiler/target options: -O0 -march=armv8-a -fdump-ipa-targetclone1-details. Additional source directives: none. Local include dependencies or helper fragments: sources/gcc/gcc/testsuite/gcc.target/aarch64/fmv_priority.in. The surrounding dependency model is GCC's DejaGnu testsuite: target predicates, scan directives, ACLE headers, and occasional common support headers do most of the integration work.

## Integration points
The file plugs into the GCC testsuite through DejaGnu directives that choose compile/assemble/run mode, gate on AArch64 feature availability, and then assert one of three outcomes: exact diagnostics, exact symbol/assembler fragments, or clean runtime completion. Harness modes: compile }. Skip/xfail conditions: none. Key `dg-final` scans: Version order for fn/\[0-9\]+:\\nfn\.default/\[0-9\]+\\n, targetclone1, fn\.default/\[0-9\]+\\nfn\._Mrng/\[0-9\]+\\nfn\._Mflagm/\[0-9\]+\\n, fn\._Mflagm/\[0-9\]+\\nfn\._Mflagm2/\[0-9\]+\\nfn\._Mlse/\[0-9\]+\\n, fn\._Mlse/\[0-9\]+\\nfn\._Mfp/\[0-9\]+\\nfn\._Msimd/\[0-9\]+\\n, fn\._Msimd/\[0-9\]+\\nfn\._Mdotprod/\[0-9\]+\\nfn\._Msm4/\[0-9\]+\\n, and 20 more. Expected diagnostics/messages: none.

## Risks
Function multiversioning and IFUNC coverage is ABI-sensitive; resolver naming, symbol typing, and feature-priority policy changes can invalidate the assumptions encoded here.

## Test/build signals
Primary harness mode: compile }. Effective-target gates: none. IFUNC requirements:  }. Extra build flags: -O0 -march=armv8-a -fdump-ipa-targetclone1-details. The file contains 25 `dg-final` postconditions, 0 warning directives, 0 error directives, and 0 message directives. Success is signaled by the requested compile/assemble/run stage completing and then matching any follow-up assembler, dump, or diagnostic expectations without unexpected failures.
