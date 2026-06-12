# Research: sources/gcc/gcc/testsuite/gcc.dg/ipa/fopt-info-inline-1.c

## Purpose
This file is a GCC testsuite IPA optimization regression case for `fopt-info-inline-1.c`. It is exercised through DejaGnu as a `none` testcase and encodes its expected compiler behavior directly in inline directives. It focuses on inliner heuristics and whether optimization remarks expose the expected profitable or rejected decisions. The visible code surface centers on foo, bar, boo, compute, not_available, get_input, and 2 more. Scenario shaping options include -O3 -fopt-info-inline-optimized-missed -fno-ipa-vrp.

## Important APIs/data structures
- Functions declared or defined in the testcase: foo, bar, boo, compute, not_available, get_input, test_1, test_2.
- `extern` contracts depended on by the testcase: v_b, result, not_available.
- File-scope objects or declaration anchors: v_b, result.
- GCC attributes under test: noinline,noclone.

## Control flow
Execution and optimization pressure flow through foo, bar, boo, compute, not_available, get_input, test_1, test_2. Visible statement structure includes 6 `return`. Optimization-remark control flow is also observed through messages like Inlining foo/\[0-9\]+ into boo/\[0-9\]+, Inlining bar/\[0-9\]+ into boo/\[0-9\]+, Inlining boo/\[0-9\]+ into compute/\[0-9\]+, and 2 more.

## Dependencies
Attribute parsing and propagation matter via noinline,noclone. The testcase assumes definitions from the harness or companion objects for v_b, result, not_available. Compiler-pass dependencies are explicitly selected by options such as -O3 -fopt-info-inline-optimized-missed -fno-ipa-vrp. Because this is under `gcc.dg/ipa`, it depends on interprocedural analysis dumps and the pass pipeline staying stable enough for the checked facts to be emitted.

## Integration points
`dg-options` contributes -O3 -fopt-info-inline-optimized-missed -fno-ipa-vrp. `dg-optimized` contributes Inlining foo/\[0-9\]+ into boo/\[0-9\]+, Inlining bar/\[0-9\]+ into boo/\[0-9\]+, Inlining boo/\[0-9\]+ into compute/\[0-9\]+. `dg-missed` contributes not inlinable: test_1/\[0-9\]+ -> get_input/\[0-9\]+, function not inlinable, not inlinable: test_2/\[0-9\]+ -> not_available/\[0-9\]+, function body not available. The path `sources/gcc/gcc/testsuite/gcc.dg/ipa/fopt-info-inline-1.c` is integrated through the standard `gcc.dg` DejaGnu harness rather than through library-level runtime fixtures.

## Risks
The contract depends on exact diagnostics or optimization remarks, so wording and site changes can break the testcase without changing user-visible semantics. Attribute semantics are central, so parser or propagation refactors can invalidate the expectation. IPA cases are especially sensitive to pass ordering, profitability heuristics, and dump text emitted by interprocedural analyses.

## Test/build signals
Build/test signal summary: 44 source lines, 942 bytes, 1 `dg-options` marker(s), 3 `dg-optimized` marker(s), 2 `dg-missed` marker(s), attribute coverage, IPA dump or IPA-behavior coverage.
