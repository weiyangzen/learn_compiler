# Research: sources/gcc/gcc/testsuite/gcc.target/s390/unaligned-1.c

## Purpose
This file is a GCC s390 testsuite compile-and-scan testcase named `unaligned-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. DejaGNU drives it as a `compile` case, and the embedded directives define what backend artifact or runtime behavior counts as success. It exists to lock down whether `-munaligned-symbols` blocks `larl` formation for potentially unaligned or weak references. The scenario is shaped by compiler options such as -O3 -march=z900 -fno-section-anchors -munaligned-symbols. The visible callable surface is foo, f1, f2, f3, f4, f5, f6.

## Important APIs/data structures
- Function definitions in the file: foo, f1, f2, f3, f4, f5, f6.
- File-scope objects, TLS variables, or fixtures: extern_char, extern_explicitly_aligned_char, extern_explicitly_unaligned_char, extern_weak_char, extern_explicitly_aligned_weak_char, extern_explicitly_unaligned_weak_char, normal_char, explicitly_unaligned_char, weak_char, explicitly_aligned_weak_char, explicitly_unaligned_weak_char, extern_int, extern_explicitly_aligned_int, extern_explicitly_unaligned_int, extern_weak_int, extern_explicitly_aligned_weak_int, and 12 more.
- GCC attributes used as part of the contract: aligned, weak.

## Control flow
- The file keeps control flow shallow so one backend transformation dominates the observable result.
- Raw source flow-shaping constructs include 7 `return` site(s).
- Final validation is delegated partly to scan directives such as larl\t%r\[0-9\]*,extern_char\n, larl\t%r\[0-9\]*,extern_explicitly_aligned_char\n, larl\t%r\[0-9\]*,extern_explicitly_unaligned_char\n, larl\t%r\[0-9\]*,extern_weak_char\n, larl\t%r\[0-9\]*,extern_explicitly_aligned_weak_char\n, larl\t%r\[0-9\]*,extern_explicitly_unaligned_weak_char\n, and 22 more, so DejaGNU checks compiler artifacts after compilation.
- Named entry points participating directly in this flow are foo, f1, f2, f3, f4, f5, f6.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -O3 -march=z900 -fno-section-anchors -munaligned-symbols.
- Attribute and ABI-sensitive behavior depends on GCC honoring: aligned, weak.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so assembler fragments, dump patterns, or runtime aborts become the pass/fail interface.
- Its strongest integration point is artifact checking, especially larl\t%r\[0-9\]*,extern_char\n, larl\t%r\[0-9\]*,extern_explicitly_aligned_char\n, larl\t%r\[0-9\]*,extern_explicitly_unaligned_char\n, larl\t%r\[0-9\]*,extern_weak_char\n, larl\t%r\[0-9\]*,extern_explicitly_aligned_weak_char\n, larl\t%r\[0-9\]*,extern_explicitly_unaligned_weak_char\n, larl\t%r\[0-9\]*,normal_char\n, larl\t%r\[0-9\]*,explicitly_unaligned_char\n, and 20 more, which couples the testcase to s390 backend instruction selection, ABI lowering, or vectorizer output.
- Attribute handling is part of the integration surface through aligned, weak.

## Risks
- Artifact scans validate representation more than full semantics; GCC could still emit larl\t%r\[0-9\]*,extern_char\n, larl\t%r\[0-9\]*,extern_explicitly_aligned_char\n, larl\t%r\[0-9\]*,extern_explicitly_unaligned_char\n, larl\t%r\[0-9\]*,extern_weak_char\n, and 24 more while hiding nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI, NaN, aliasing, or edge-value bugs can stay invisible if the expected pattern still appears.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -O3 -march=z900 -fno-section-anchors -munaligned-symbols.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-times "larl\t%r\[0-9\]*,extern_char\n" 0 } } */, /* { dg-final { scan-assembler-times "larl\t%r\[0-9\]*,extern_explicitly_aligned_char\n" 1 } } */, /* { dg-final { scan-assembler-times "larl\t%r\[0-9\]*,extern_explicitly_unaligned_char\n" 0 } } */, /* { dg-final { scan-assembler-times "larl\t%r\[0-9\]*,extern_weak_char\n" 0 } } */, /* { dg-final { scan-assembler-times "larl\t%r\[0-9\]*,extern_explicitly_aligned_weak_char\n" 1 } } */, /* { dg-final { scan-assembler-times "larl\t%r\[0-9\]*,extern_explicitly_unaligned_weak_char\n" 0 } } */, and 22 more.
