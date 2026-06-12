# Research: sources/gcc/gcc/testsuite/gcc.target/s390/target-attribute/tattr-m64-30.c

## Purpose
This GCC testsuite source is a functional S/390 target-options regression for `zvector`. It verifies switching the zvector mode with pragma-only coverage when the TU default starts at `-mno-zvector` through function-local `target` state, repeated option clauses where the last setting should win, pragma reset behavior, and baseline restoration before the final probe. The TU default is `-mno-zvector`, so this is the inverse coverage of `tattr-m64-29.c`: it proves that pragmas can enable zvector for selected functions only.

## Important APIs/data structures
- DejaGnu drives the file through `dg-do assemble`, `dg-require-effective-target target_attribute`, and many `dg-final { scan-assembler ... }` checks instead of executing code.
- The observable data structure is the `fn:` annotation stream emitted by `-mdebug`; `fn_default_start` establishes the baseline token set `ar4`, `tu7`, `ss2048`, `sg16`, `bc1`, `wf512`, `hd0`, `ba1`, `hf0`, `vx0`, `ht0`, `ps0`, `se1`, `zv0`, `mv1`, `wd0`, while the specific state under test is tracked through `zv0`/`zv1`.
- Empty probe functions such as `fn_default_start`, `fn_default_end`, and the `fn_pragma_*` family isolate option-state changes without adding unrelated code generation noise.
- Function-local overrides use `__attribute__((target("...")))` with these exact payloads: none in this file.
- Pragma-based overrides use `#pragma GCC target("...")` with these payloads: `no-zvector`, `zvector`, followed by `#pragma GCC reset_options` to restore the TU defaults.

## Control flow
- The file opens with `fn_default_start`, an empty probe that records the translation-unit baseline in the assembler `fn:` annotation stream produced by `-mdebug`.
- The pragma block uses `fn_pragma_0`, `fn_pragma_0_default`, `fn_pragma_1`, `fn_pragma_1_default`, `fn_pragma_1_0`, `fn_pragma_0_1` plus `#pragma GCC reset_options` to validate single pragmas, stacked pragmas in both orders, and restoration to the command-line baseline.
- This source stops after pragma coverage; it does not add an attribute block or a pragma-plus-attribute conflict block.
- The file closes with `fn_default_end`, which confirms that later test fragments did not perturb the baseline outside their intended scope.

## Dependencies
- The file depends on GCC's S/390 backend recognizing the listed `-m...` options and reflecting the per-function option state in `-mdebug` assembler annotations.
- It depends on the C front end's handling of `__attribute__((target(...)))`, `#pragma GCC target`, and `#pragma GCC reset_options` for target-specific option stacks.
- The test harness dependency is DejaGnu's assembler scanning support, especially `scan-assembler`, which matches exact debug-token strings in the saved assembly output.

## Integration points
- Command-line defaults from `dg-options` establish the starting backend option state; every later attribute or pragma mutates that state for one function or lexical region only.
- Front-end parsing feeds per-function target options into the S/390 backend, which then emits the `fn:` metadata consumed by the final `scan-assembler` assertions.
- This file specifically integrates pragma stacking with the backend option stack; its coverage surface is pragma order, pragma reset, and preservation of the TU baseline.

## Risks
- The checks are tied to exact `-mdebug` mnemonics in the assembler output, so harmless formatting or token-name changes in the backend can break the test.
- Each probe function is empty, which means the test validates per-function option state reporting rather than downstream instruction selection or runtime behavior.
- The test is gated on `lp64` and `target_attribute`, so unsupported configurations skip the file and reduce coverage.
- Because this file only exercises `#pragma GCC target`, regressions in parsing or applying the equivalent function attribute are not covered here.

## Test/build signals
- Build mode: `/* { dg-do assemble { target { lp64 } } } */`.
- Effective-target gate: `/* { dg-require-effective-target target_attribute } */`.
- Baseline options: `-save-temps -mdebug -m64 -march=z10 -mtune=z13 -mstack-size=2048 -mstack-guard=16 -mbranch-cost=1 -mwarn-framesize=512 -mno-hard-dfp -mbackchain -msoft-float -mno-vx -mno-htm -mno-packed-stack -msmall-exec -mno-zvector -mmvcle -mzarch -mno-warn-dynamicstack`.
- Verification signal: the file performs assembler scans for every probe function, checking both the focus token `zv0`/`zv1` and the rest of the stable baseline tokens to prove that only the intended option changed.
