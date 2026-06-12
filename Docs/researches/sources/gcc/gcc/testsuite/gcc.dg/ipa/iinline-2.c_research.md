# Research: sources/gcc/gcc/testsuite/gcc.dg/ipa/iinline-2.c

## Purpose
This file is a GCC testsuite IPA optimization regression case for `iinline-2.c`. It is exercised through DejaGnu as a `compile` testcase and encodes its expected compiler behavior directly in inline directives. It focuses on interprocedural constant propagation, cloning, and specialization decisions visible in IPA dumps. The visible code surface centers on non_existent, get_input, hooray, main. Scenario shaping options include -O3 -c -fdump-ipa-inline -fno-early-inlining -fno-ipa-cp.

## Important APIs/data structures
- Functions declared or defined in the testcase: non_existent, get_input, hooray, main.
- `extern` contracts depended on by the testcase: non_existent.
- GCC attributes under test: noinline,noclone.

## Control flow
Execution and optimization pressure flow through non_existent, get_input, hooray, main. Visible statement structure includes 1 `for`, 2 `return`. Post-compile validation is driven by pattern checks such as hooray\[^\\n\]*inline copy in main, hip2\[^\\n\]*inline copy in main.

## Dependencies
Attribute parsing and propagation matter via noinline,noclone. The testcase assumes definitions from the harness or companion objects for non_existent. Compiler-pass dependencies are explicitly selected by options such as -O3 -c -fdump-ipa-inline -fno-early-inlining -fno-ipa-cp. Because this is under `gcc.dg/ipa`, it depends on interprocedural analysis dumps and the pass pipeline staying stable enough for the checked facts to be emitted.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -O3 -c -fdump-ipa-inline -fno-early-inlining -fno-ipa-cp. `dg-final` appears 2 time(s) to gate execution or verify the final compiler artifact. Checked dump streams or pass outputs include inline. Artifact integration is expressed through scan patterns such as hooray\[^\\n\]*inline copy in main, hip2\[^\\n\]*inline copy in main. The path `sources/gcc/gcc/testsuite/gcc.dg/ipa/iinline-2.c` is integrated through the standard `gcc.dg` DejaGnu harness rather than through library-level runtime fixtures.

## Risks
Pattern scans over assembly or dumps are brittle when pass names, dump formatting, or symbol spelling changes. Attribute semantics are central, so parser or propagation refactors can invalidate the expectation. IPA cases are especially sensitive to pass ordering, profitability heuristics, and dump text emitted by interprocedural analyses.

## Test/build signals
Build/test signal summary: 40 source lines, 783 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 2 `dg-final` marker(s), attribute coverage, artifact scan coverage, IPA dump or IPA-behavior coverage.
