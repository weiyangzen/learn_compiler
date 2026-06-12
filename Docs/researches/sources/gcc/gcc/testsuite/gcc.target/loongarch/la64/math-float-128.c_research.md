# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/la64/math-float-128.c

## Purpose
This file is a GCC testsuite compile-only testcase named `math-float-128.c` under `sources/gcc/gcc/testsuite/gcc.target/loongarch/la64`. The harness runs it as a `compile` case through DejaGnu, and the file-local directives define the pass/fail condition. It is centered on LoongArch intrinsic or builtin lowering, so the ABI-visible helper names and the exact instruction selection are the primary regression surface. The visible callable surface is my_fabsq1, __builtin_fabsq, my_fabsq2, my_copysignq1, __builtin_copysignq, my_copysignq2, my_infq1, __builtin_infq, my_infq2, my_huge_valq1, and 8 more. Scenario-shaping compiler options include -march=loongarch64 -O2.

## Important APIs/data structures
- Function definitions in the file: my_fabsq1, my_fabsq2, my_copysignq1, my_copysignq2, my_infq1, my_infq2, my_huge_valq1, my_huge_valq2, my_nanq1, my_nanq2, my_nansq1, my_nansq2.
- Target-specific builtin or intrinsic entry points: __builtin_fabsq, __builtin_copysignq, __builtin_infq, __builtin_huge_valq, __builtin_nanq, __builtin_nansq.

## Control flow
- The source uses small wrapper functions with minimal branching so the backend pattern under test is easy to isolate in dumps or assembler output.
- Observable flow-shaping constructs in the raw source include 12 `return` site(s).
- Final validation is delegated to testsuite scans such as my_fabsq2:.*\\bl\t%plt\\(__builtin_fabsq\\).*my_fabsq2, my_copysignq2:.*\\bl\t%plt\\(__builtin_copysignq\\).*my_copysignq2, my_infq2:.*\\bl\t%plt\\(__builtin_infq\\).*my_infq2, my_huge_valq2:.*\\bl\t%plt\\(__builtin_huge_valq\\).*my_huge_valq2, my_nanq2:.*\\bl\t%plt\\(__builtin_nanq\\).*my_nanq2, my_nansq2:.*\\bl\t%plt\\(__builtin_nansq\\).*my_nansq2, so the last phase of control flow happens in DejaGnu rather than inside the testcase itself.
- Named function entry points participating directly in this flow are my_fabsq1, __builtin_fabsq, my_fabsq2, my_copysignq1, __builtin_copysignq, my_copysignq2, my_infq1, __builtin_infq, my_infq2, my_huge_valq1, __builtin_huge_valq, my_huge_valq2, and 6 more.

## Dependencies
- DejaGnu action and target gating come from `dg-do compile` with effective-target requirements none.
- Compiler-option dependencies encoded in-source: -march=loongarch64 -O2.

## Integration points
- The file integrates with the GCC testsuite harness through DejaGnu directives embedded in comments, which turn diagnostics, dumps, or assembler fragments into pass/fail signals.
- Its strongest integration point is the backend artifact checker, especially my_fabsq2:.*\\bl\t%plt\\(__builtin_fabsq\\).*my_fabsq2, my_copysignq2:.*\\bl\t%plt\\(__builtin_copysignq\\).*my_copysignq2, my_infq2:.*\\bl\t%plt\\(__builtin_infq\\).*my_infq2, my_huge_valq2:.*\\bl\t%plt\\(__builtin_huge_valq\\).*my_huge_valq2, my_nanq2:.*\\bl\t%plt\\(__builtin_nanq\\).*my_nanq2, my_nansq2:.*\\bl\t%plt\\(__builtin_nansq\\).*my_nansq2, which couples this source to LoongArch or IA-64 instruction-selection details.
- Source calls to __builtin_fabsq, __builtin_copysignq, __builtin_infq, __builtin_huge_valq, __builtin_nanq, __builtin_nansq integrate front-end declarations with target-specific builtin expansion in the backend.

## Risks
- Artifact scans validate shape more than semantics; a backend could still generate my_fabsq2:.*\\bl\t%plt\\(__builtin_fabsq\\).*my_fabsq2, my_copysignq2:.*\\bl\t%plt\\(__builtin_copysignq\\).*my_copysignq2, my_infq2:.*\\bl\t%plt\\(__builtin_infq\\).*my_infq2, my_huge_valq2:.*\\bl\t%plt\\(__builtin_huge_valq\\).*my_huge_valq2, and 2 more while hiding unrelated correctness or performance regressions.
- Most coverage here is compile-time only, so runtime ABI, exception, or data-corruption issues can remain invisible if the emitted text still matches expectations.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -march=loongarch64 -O2.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-not "my_fabsq2:.*\\bl\t%plt\\(__builtin_fabsq\\).*my_fabsq2" } } */, /* { dg-final { scan-assembler-not "my_copysignq2:.*\\bl\t%plt\\(__builtin_copysignq\\).*my_copysignq2" } } */, /* { dg-final { scan-assembler-not "my_infq2:.*\\bl\t%plt\\(__builtin_infq\\).*my_infq2" } } */, /* { dg-final { scan-assembler-not "my_huge_valq2:.*\\bl\t%plt\\(__builtin_huge_valq\\).*my_huge_valq2" } } */, /* { dg-final { scan-assembler-not "my_nanq2:.*\\bl\t%plt\\(__builtin_nanq\\).*my_nanq2" } } */, /* { dg-final { scan-assembler-not "my_nansq2:.*\\bl\t%plt\\(__builtin_nansq\\).*my_nansq2" } } */.
