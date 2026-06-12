# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sse-26.c

## Purpose
This file is an option-only wrapper around `sse-13.c`. Within the bounds of the listed sources, its visible role is to rerun that sibling compile test under a deliberately restricted ISA configuration where only a narrow SSE/MMX subset remains enabled.

## Important APIs/Data Structures
- Headers: `sse-13.c`.

## Control Flow
- There is almost no local control flow: preprocessing configures the compilation environment, then the included source contributes the real test body.

## Dependencies
- Primary compiler options: `-O2 -Werror-implicit-function-declaration -march=k8 -msse2 -mmmx -mno-sse3 -mno-3dnow -mno-fma -mno-fxsr -mno-xsave -mno-rtm -mno-prfchw -mno-rdseed -mno-adx -mno-clflushopt -mno-xsavec -mno-xsaves -mno-clwb -mno-mwaitx -mno-clzero -mno-pku -mno-rdpid -mno-gfni -mno-shstk -mno-vaes -mno-vpclmulqdq`.
- Additional testsuite options: `bind_pic_locally`.

## Integration Points
- The testcase integrates with GCC mainly through target-specific vector/intrinsic syntax and DejaGnu directives rather than through project-local helper code.

## Risks
- This wrapper contributes almost no independent logic, so failures often originate in the included sibling file or in the altered compiler options rather than in the wrapper itself.

## Test/Build Signals
- Mode: `compile`.
- Key compile flags: `-O2 -Werror-implicit-function-declaration -march=k8 -msse2 -mmmx -mno-sse3 -mno-3dnow -mno-fma -mno-fxsr -mno-xsave -mno-rtm -mno-prfchw -mno-rdseed -mno-adx -mno-clflushopt -mno-xsavec -mno-xsaves -mno-clwb -mno-mwaitx -mno-clzero -mno-pku -mno-rdpid -mno-gfni -mno-shstk -mno-vaes -mno-vpclmulqdq`.
