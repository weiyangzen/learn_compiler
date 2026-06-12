# Research: sources/gcc/gcc/testsuite/gcc.target/s390/target-attribute/tattr-m64-32.c

## Purpose
This GCC testsuite source is a functional S/390 target-options regression for `warn-dynamicstack`. It verifies switching dynamic-stack warnings between `no-warn-dynamicstack` and `warn-dynamicstack` with a default disabled configuration through function-local `target` state, repeated option clauses where the last setting should win, pragma reset behavior, and baseline restoration before the final probe. The TU default is `-mno-warn-dynamicstack`, so this is the inverse coverage of `tattr-m64-31.c`: it validates selective enabling of the warning behavior.

## Important APIs/data structures
- DejaGnu drives the file through `dg-do assemble`, `dg-require-effective-target target_attribute`, and many `dg-final { scan-assembler ... }` checks instead of executing code.
- The observable data structure is the `fn:` annotation stream emitted by `-mdebug`; `fn_default_start` establishes the baseline token set `ar4`, `tu7`, `ss2048`, `sg16`, `bc1`, `wf512`, `hd0`, `ba1`, `hf0`, `vx0`, `ht0`, `ps0`, `se1`, `zv0`, `mv1`, `wd0`, while the specific state under test is tracked through `wd0`/`wd1`.
- Empty probe functions such as `fn_default_start`, `fn_default_end`, the `fn_att_*` family, the `fn_pragma_*` family, and the `fn_pragma_*_att_*` family isolate option-state changes without adding unrelated code generation noise.
- Function-local overrides use `__attribute__((target("...")))` with these exact payloads: `no-warn-dynamicstack`, `warn-dynamicstack`, `warn-dynamicstack,no-warn-dynamicstack`, `no-warn-dynamicstack,warn-dynamicstack`.
- Pragma-based overrides use `#pragma GCC target("...")` with these payloads: `no-warn-dynamicstack`, `warn-dynamicstack`, followed by `#pragma GCC reset_options` to restore the TU defaults.

## Control flow
- The file opens with `fn_default_start`, an empty probe that records the translation-unit baseline in the assembler `fn:` annotation stream produced by `-mdebug`.
- The attribute block covers direct overrides and last-option-wins cases through `fn_att_0`, `fn_att_0_default`, `fn_att_1`, `fn_att_1_default`, `fn_att_1_0`, `fn_att_0_1`; the paired `*_default` probes immediately afterward check that attribute state does not leak to later functions.
- The pragma block uses `fn_pragma_0`, `fn_pragma_0_default`, `fn_pragma_1`, `fn_pragma_1_default`, `fn_pragma_1_0`, `fn_pragma_0_1` plus `#pragma GCC reset_options` to validate single pragmas, stacked pragmas in both orders, and restoration to the command-line baseline.
- The mixed block uses `fn_pragma_0_att_0`, `fn_pragma_1_att_0`, `fn_pragma_0_att_1`, `fn_pragma_1_att_1` to show how `#pragma GCC target` interacts with function-local `__attribute__((target(...)))`, especially when the two request conflicting states for the same switch.
- The file closes with `fn_default_end`, which confirms that later test fragments did not perturb the baseline outside their intended scope.

## Dependencies
- The file depends on GCC's S/390 backend recognizing the listed `-m...` options and reflecting the per-function option state in `-mdebug` assembler annotations.
- It depends on the C front end's handling of `__attribute__((target(...)))`, `#pragma GCC target`, and `#pragma GCC reset_options` for target-specific option stacks.
- The test harness dependency is DejaGnu's assembler scanning support, especially `scan-assembler`, which matches exact debug-token strings in the saved assembly output.

## Integration points
- Command-line defaults from `dg-options` establish the starting backend option state; every later attribute or pragma mutates that state for one function or lexical region only.
- Front-end parsing feeds per-function target options into the S/390 backend, which then emits the `fn:` metadata consumed by the final `scan-assembler` assertions.
- The mixed `pragma + attribute` functions are the integration stress point: they show whether a surrounding pragma and a function attribute compose correctly or whether the function attribute overrides the surrounding state for the focused switch.

## Risks
- The checks are tied to exact `-mdebug` mnemonics in the assembler output, so harmless formatting or token-name changes in the backend can break the test.
- Each probe function is empty, which means the test validates per-function option state reporting rather than downstream instruction selection or runtime behavior.
- The test is gated on `lp64` and `target_attribute`, so unsupported configurations skip the file and reduce coverage.
- The file assumes attribute precedence and pragma reset semantics through scan patterns; a backend bug that leaves the debug tokens unchanged could still escape detection.

## Test/build signals
- Build mode: `/* { dg-do assemble { target { lp64 } } } */`.
- Effective-target gate: `/* { dg-require-effective-target target_attribute } */`.
- Baseline options: `-save-temps -mdebug -m64 -march=z10 -mtune=z13 -mstack-size=2048 -mstack-guard=16 -mbranch-cost=1 -mwarn-framesize=512 -mno-hard-dfp -mbackchain -msoft-float -mno-vx -mno-htm -mno-packed-stack -msmall-exec -mno-zvector -mmvcle -mzarch -mno-warn-dynamicstack`.
- Verification signal: the file performs assembler scans for every probe function, checking both the focus token `wd0`/`wd1` and the rest of the stable baseline tokens to prove that only the intended option changed.
