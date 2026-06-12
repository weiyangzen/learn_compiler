# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/abd-lasx.c

## Purpose
This file is a GCC testsuite compile-only testcase named `abd-lasx.c` under `sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx`. The harness runs it as a `compile` case through DejaGnu, and the file-local directives define the pass/fail condition. It drives LASX vectorization or combine patterns and relies on loop-shaped source plus final opcode scans to pin the backend to the intended vector instructions. The source leans on macro-generated coverage via FUNC1, FUNC2. Scenario-shaping compiler options include -O3 -mlasx -fdump-rtl-expand-all.

## Important APIs/data structures
- Preprocessor-driven API surface: FUNC1(char), FUNC1(short), FUNC1(int), FUNC1(long), FUNC2(char), FUNC2(short), FUNC2(int), FUNC2(long).

## Control flow
- Much of the effective control flow is created by macro expansion, which lets one source template stamp out several closely related functions or loops for backend coverage.
- Observable flow-shaping constructs in the raw source include 4 `for` loop(s).
- Final validation is delegated to testsuite scans such as sabd2_char:.*\txvabsd\\.b.*-sabd2_char, uabd2_char:.*\txvabsd\\.bu.*-uabd2_char, sabd2_short:.*\txvabsd\\.h.*-sabd2_short, uabd2_short:.*\txvabsd\\.hu.*-uabd2_short, sabd2_int:.*\txvabsd\\.w.*-sabd2_int, uabd2_int:.*\txvabsd\\.wu.*-uabd2_int, and 8 more, so the last phase of control flow happens in DejaGnu rather than inside the testcase itself.
- Dump-based checks read backend artifacts from expand to verify optimizer or RTL decisions after compilation.

## Dependencies
- DejaGnu action and target gating come from `dg-do compile` with effective-target requirements none.
- Compiler-option dependencies encoded in-source: -O3 -mlasx -fdump-rtl-expand-all.
- Local macro definitions that shape the testcase: ABD, MAX, MIN, N, FUNC1, FUNC2.

## Integration points
- The file integrates with the GCC testsuite harness through DejaGnu directives embedded in comments, which turn diagnostics, dumps, or assembler fragments into pass/fail signals.
- Its strongest integration point is the backend artifact checker, especially sabd2_char:.*\txvabsd\\.b.*-sabd2_char, uabd2_char:.*\txvabsd\\.bu.*-uabd2_char, sabd2_short:.*\txvabsd\\.h.*-sabd2_short, uabd2_short:.*\txvabsd\\.hu.*-uabd2_short, sabd2_int:.*\txvabsd\\.w.*-sabd2_int, uabd2_int:.*\txvabsd\\.wu.*-uabd2_int, sabd2_long:.*\txvabsd\\.d.*-sabd2_long, uabd2_long:.*\txvabsd\\.du.*-uabd2_long, and 6 more, which couples this source to LoongArch or IA-64 instruction-selection details.
- LASX vector files also integrate with the loop optimizer and vectorizer, because the targeted opcodes appear only if earlier scalar code is recognized and transformed appropriately.

## Risks
- Artifact scans validate shape more than semantics; a backend could still generate sabd2_char:.*\txvabsd\\.b.*-sabd2_char, uabd2_char:.*\txvabsd\\.bu.*-uabd2_char, sabd2_short:.*\txvabsd\\.h.*-sabd2_short, uabd2_short:.*\txvabsd\\.hu.*-uabd2_short, and 10 more while hiding unrelated correctness or performance regressions.
- Most coverage here is compile-time only, so runtime ABI, exception, or data-corruption issues can remain invisible if the emitted text still matches expectations.
- Vector tests are sensitive to optimizer recognition: semantically equivalent loop rewrites can invalidate regex expectations without indicating a real regression.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -O3 -mlasx -fdump-rtl-expand-all.
- Final scan directives recorded in comments: /* { dg-final { scan-rtl-dump "Function sabd1_char.*ABD.*Function uabd1_char" "expand" } } */, /* { dg-final { scan-rtl-dump "Function uabd1_char.*ABD.*Function sabd1_short" "expand" } } */, /* { dg-final { scan-rtl-dump "Function sabd1_short.*ABD.*Function uabd1_short" "expand" } } */, /* { dg-final { scan-rtl-dump "Function uabd1_short.*ABD.*Function sabd1_int" "expand" } } */, /* { dg-final { scan-rtl-dump "Function sabd1_int.*ABD.*Function uabd1_int" "expand" } } */, /* { dg-final { scan-rtl-dump "Function sabd1_long.*ABD.*Function uabd1_long" "expand" } } */, and 8 more.
- Dump-file expectations touch compiler phases named expand.
