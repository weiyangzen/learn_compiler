# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/savres.c

## Purpose
Compile or run test centered on builtin handling, especially __builtin_abort, __builtin_vec_vcmpeq_p. It is a runnable testsuite case, so success depends on executing the compiled artifact under the encoded target constraints.

## Important APIs/Data Structures
Defined functions: b_all, b_cvfr, b_vfr, b_cvf, b_vf, b_cvr, b_vr, b_cv, b_v, b_cfr, b_fr, b_cf, and 92 more. Builtin surface: __builtin_abort, __builtin_vec_vcmpeq_p. Preprocessor controls include abort, vec_all_eq, SET, SET_GPR, SET_FPR, SET_VR, SET_CR, TRASH_GPR, TRASH_FPR, TRASH_VR, and 50 more.

## Control Flow
Control flow is organized around helper routine(s) b_all, b_cvfr, b_vfr, b_cvf, b_vf, b_cvr, b_vr, b_cv, and 96 more; for compile-only tests the harness mainly observes whether GCC lowers those routines as intended.

## Dependencies
Harness dependencies: modes=run; options=-fno-inline -fomit-frame-pointer -fno-rename-registers; extra_options=-mdynamic-no-pic.

## Integration Points
Integration is limited to the GCC testsuite harness and the target-specific backend selected by the file-local directives.

## Risks
Runtime validation fails hard via `abort`, so even small semantic drift in folding or instruction selection will surface immediately.

## Test/Build Signals
Build/test signals come from these directives: modes=run; options=-fno-inline -fomit-frame-pointer -fno-rename-registers; extra_options=-mdynamic-no-pic. Although the runtime entry point may come from an included harness header, passing still requires a successful run under the encoded target constraints.

