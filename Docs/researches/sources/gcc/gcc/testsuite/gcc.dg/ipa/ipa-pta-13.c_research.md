# Research: sources/gcc/gcc/testsuite/gcc.dg/ipa/ipa-pta-13.c

## Purpose
This file is a GCC testsuite IPA optimization regression case for `ipa-pta-13.c`. It is exercised through DejaGnu as a `link` testcase and encodes its expected compiler behavior directly in inline directives. It focuses on interprocedural points-to analysis and whether pointer targets survive indirect-call and alias reasoning. The visible code surface centers on local, local_address_taken, link_error, main. Scenario shaping options include -O2 -fipa-pta -fdump-ipa-pta2-details -fdump-tree-fre3 -fno-ipa-icf -fno-ipa-modref.

## Important APIs/data structures
- Functions declared or defined in the testcase: local, local_address_taken, link_error, main.
- `extern` contracts depended on by the testcase: link_error.
- File-scope objects or declaration anchors: y, anyfn_global.
- GCC attributes under test: noinline,noclone.

## Control flow
Execution and optimization pressure flow through local, local_address_taken, link_error, main. Visible statement structure includes 1 `if`, 1 `for`, 1 `return`. Post-compile validation is driven by pattern checks such as = x;, ex = &local_address_taken, local_address_taken.arg0 = { ESCAPED NONLOCAL y x }, local_address_taken.clobber = { ESCAPED NONLOCAL y x }, and 2 more.

## Dependencies
Attribute parsing and propagation matter via noinline,noclone. The testcase assumes definitions from the harness or companion objects for link_error. Compiler-pass dependencies are explicitly selected by options such as -O2 -fipa-pta -fdump-ipa-pta2-details -fdump-tree-fre3 -fno-ipa-icf -fno-ipa-modref. Because this is under `gcc.dg/ipa`, it depends on interprocedural analysis dumps and the pass pipeline staying stable enough for the checked facts to be emitted.

## Integration points
`dg-do` contributes link. `dg-options` contributes -O2 -fipa-pta -fdump-ipa-pta2-details -fdump-tree-fre3 -fno-ipa-icf -fno-ipa-modref. `dg-final` appears 6 time(s) to gate execution or verify the final compiler artifact. Checked dump streams or pass outputs include pta2, fre3. Artifact integration is expressed through scan patterns such as = x;, ex = &local_address_taken, local_address_taken.arg0 = { ESCAPED NONLOCAL y x }, local_address_taken.clobber = { ESCAPED NONLOCAL y x }, and 2 more. The path `sources/gcc/gcc/testsuite/gcc.dg/ipa/ipa-pta-13.c` is integrated through the standard `gcc.dg` DejaGnu harness rather than through library-level runtime fixtures.

## Risks
Pattern scans over assembly or dumps are brittle when pass names, dump formatting, or symbol spelling changes. Attribute semantics are central, so parser or propagation refactors can invalidate the expectation. IPA cases are especially sensitive to pass ordering, profitability heuristics, and dump text emitted by interprocedural analyses.

## Test/build signals
Build/test signal summary: 60 source lines, 2178 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 6 `dg-final` marker(s), attribute coverage, artifact scan coverage, IPA dump or IPA-behavior coverage.
