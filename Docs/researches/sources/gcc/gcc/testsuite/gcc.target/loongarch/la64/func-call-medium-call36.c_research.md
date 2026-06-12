# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/la64/func-call-medium-call36.c

## Purpose
This file is a GCC testsuite compile-only testcase named `func-call-medium-call36.c` under `sources/gcc/gcc/testsuite/gcc.target/loongarch/la64`. The harness runs it as a `compile` case through DejaGnu, and the file-local directives define the pass/fail condition. It locks down LoongArch relocation, code-model, or external call/addressing sequences, where assembler shape is the intended oracle. The visible callable surface is func, test, func_value, test_value, func_multi, test_multi. Scenario-shaping compiler options include -mcmodel=medium -mexplicit-relocs -fdump-rtl-final -O2.

## Important APIs/data structures
- Function definitions in the file: test, test_value, test_multi.
- External symbols referenced or redeclared: func, func_value, func_multi.
- Global objects or file-scope declarations participating in the test: b.
- User-declared data structures and type aliases: structs t.

## Control flow
- The source uses small wrapper functions with minimal branching so the backend pattern under test is easy to isolate in dumps or assembler output.
- Final validation is delegated to testsuite scans such as test:.*pcaddu18i\t\\\$r12,%call36\\(func\\), test_value:.*pcaddu18i\t\\\$r12,%call36\\(func_value\\), test_multi:.*pcaddu18i\t\\\$r12,%call36\\(func_multi\\), \\(clobber \\(reg:DI 12 \\\$r12\\)\\), so the last phase of control flow happens in DejaGnu rather than inside the testcase itself.
- Named function entry points participating directly in this flow are func, test, func_value, test_value, func_multi, test_multi.

## Dependencies
- DejaGnu action and target gating come from `dg-do compile` with effective-target requirements loongarch_call36_support.
- Compiler-option dependencies encoded in-source: -mcmodel=medium -mexplicit-relocs -fdump-rtl-final -O2.

## Integration points
- The file integrates with the GCC testsuite harness through DejaGnu directives embedded in comments, which turn diagnostics, dumps, or assembler fragments into pass/fail signals.
- Its strongest integration point is the backend artifact checker, especially test:.*pcaddu18i\t\\\$r12,%call36\\(func\\), test_value:.*pcaddu18i\t\\\$r12,%call36\\(func_value\\), test_multi:.*pcaddu18i\t\\\$r12,%call36\\(func_multi\\), \\(clobber \\(reg:DI 12 \\\$r12\\)\\), which couples this source to LoongArch or IA-64 instruction-selection details.

## Risks
- Artifact scans validate shape more than semantics; a backend could still generate test:.*pcaddu18i\t\\\$r12,%call36\\(func\\), test_value:.*pcaddu18i\t\\\$r12,%call36\\(func_value\\), test_multi:.*pcaddu18i\t\\\$r12,%call36\\(func_multi\\), \\(clobber \\(reg:DI 12 \\\$r12\\)\\) while hiding unrelated correctness or performance regressions.
- Most coverage here is compile-time only, so runtime ABI, exception, or data-corruption issues can remain invisible if the emitted text still matches expectations.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -mcmodel=medium -mexplicit-relocs -fdump-rtl-final -O2.
- Effective-target gating: loongarch_call36_support.
- Final scan directives recorded in comments: /* { dg-final { scan-rtl-dump-times "\\(clobber \\(reg:DI 12 \\\$r12\\)\\)" 3 "final" } } */, /* { dg-final { scan-assembler "test:.*pcaddu18i\t\\\$r12,%call36\\(func\\)" } } */, /* { dg-final { scan-assembler "test_value:.*pcaddu18i\t\\\$r12,%call36\\(func_value\\)" } } */, /* { dg-final { scan-assembler "test_multi:.*pcaddu18i\t\\\$r12,%call36\\(func_multi\\)" } } */.
