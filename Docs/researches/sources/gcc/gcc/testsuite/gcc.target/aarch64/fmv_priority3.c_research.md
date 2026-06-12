# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/fmv_priority3.c

## Purpose
Exercises function multiversioning priority handling on AArch64, either by proving the generated resolver chooses the highest-priority implementation as feature bits accumulate or by checking that inconsistent priority annotations are diagnosed. Top intent comments: Priority1 dotprod > sve, Priority2 dotprod > Priority1 sve, Priority1 sve > Priority1 dotprod. Declared DejaGnu modes: compile }.

## Important APIs/data structures
Attributes shaping code generation or diagnostics: target_version("dotprod;priority=1"), target_version("default"), target_version("sve"), target_version("dotprod;priority=2"), target_version("dotprod"), target_version("sve;priority=1"). AArch64-specific API/instruction vocabulary visible in the source: target_version, ifunc.

## Control flow
The file is compile-oriented: one or more small wrappers are emitted specifically to make GCC choose a particular instruction, symbol shape, or attribute expansion that DejaGnu can inspect afterward. The file contains 9 explicit return statement(s).

## Dependencies
Direct includes: none. Required effective targets: none. IFUNC harness requirements:  }. Additional compiler/target options: -O0 -fdump-ipa-targetclone1-details. Additional source directives: none. The surrounding dependency model is GCC's DejaGnu testsuite: target predicates, scan directives, ACLE headers, and occasional common support headers do most of the integration work.

## Integration points
The file plugs into the GCC testsuite through DejaGnu directives that choose compile/assemble/run mode, gate on AArch64 feature availability, and then assert one of three outcomes: exact diagnostics, exact symbol/assembler fragments, or clean runtime completion. Harness modes: compile }. Skip/xfail conditions: none. Key `dg-final` scans: Version order for foo/\[0-9\]+:\\nfoo\.default/\[0-9\]+\\nfoo\._Msve/\[0-9\]+\\nfoo\._Mdotprod/\[0-9\]+\\n, targetclone1, Version order for bar/\[0-9\]+:\\nbar\.default/\[0-9\]+\\nbar\._Msve/\[0-9\]+\\nbar\._Mdotprod/\[0-9\]+\\n, Version order for baz/\[0-9\]+:\\nbaz\.default/\[0-9\]+\\nbaz\._Mdotprod/\[0-9\]+\\nbaz\._Msve/\[0-9\]+\\n. Expected diagnostics/messages: none.

## Risks
Function multiversioning and IFUNC coverage is ABI-sensitive; resolver naming, symbol typing, and feature-priority policy changes can invalidate the assumptions encoded here.

## Test/build signals
Primary harness mode: compile }. Effective-target gates: none. IFUNC requirements:  }. Extra build flags: -O0 -fdump-ipa-targetclone1-details. The file contains 3 `dg-final` postconditions, 0 warning directives, 0 error directives, and 0 message directives. Success is signaled by the requested compile/assemble/run stage completing and then matching any follow-up assembler, dump, or diagnostic expectations without unexpected failures.
