# Research: sources/gcc/gcc/testsuite/gcc.target/gcn/cond_fmaxnm_2.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/gcn/cond_fmaxnm_2.c` is a compile-only gcn backend regression for cond fmaxnm 2. It depends on DejaGnu directives and assembly scans to pin down AMD GCN backend, especially vector lowering, libfunc selection, and SIMD builtins under "-O2 -ftree-vectorize -ffast-math -dp".

## Important APIs/Data Structures
- Preprocessor macros that generate test surface area: `FN, DEF_LOOP, TEST_TYPE, TEST_ALL`.

## Control Flow
Most of the interesting flow is macro-generated. GCC expands the templates into many similarly structured helpers, and the testsuite inspects the resulting assembly, diagnostics, or optimizer choices.

## Dependencies
Included headers or sibling sources: `<stdint.h>`. Direct `dg-options`: `"-O2 -ftree-vectorize -ffast-math -dp"`.

## Integration Points
The main integration point is the AMD GCN backend, especially vector lowering, libfunc selection, and SIMD builtins. For GCN files, vectorizer decisions and libfunc naming are part of the contract, not just raw instruction selection. `dg-final` assembly scans make the emitted textual assembly part of the observable interface.

## Risks
Instruction-selection regressions can be masked by successful compilation if combine, reload, scheduling, or builtin expansion starts choosing a different but still legal-looking sequence. Negative assembly scans are sensitive to harmless mnemonic aliases, peepholes, or pretty-printing changes.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O2 -ftree-vectorize -ffast-math -dp"`.
- `dg-final` and scan summary: 3 parsed final directive(s), 1 raw assembler scan(s), 2 counted scan(s), 1 negative scan(s), 0 warning marker(s), and 0 error marker(s).
