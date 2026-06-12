# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vec-extract.h

## Purpose
This header is the reusable test harness behind the `vec-extract-v*.c` files. It builds a matrix of `vec_extract` call sites for register values, stores, pointer loads, indexed memory, pointer-plus-constant addressing, static storage, and globals, then cross-checks variable-index and constant-index forms to catch lowering mistakes in the PowerPC backend.

## Important APIs/Data Structures
- Builtins/intrinsics: `vec_extract`.
- Top-level entry points: `check`, `deoptimize`, `deoptimize_ptr`, `get_auto_n`, `get_auto_0`, `get_auto_1`, `get_auto_2`, `get_auto_3`, `get_auto_4`, `get_auto_5`, `get_auto_6`, `get_auto_7`, `get_auto_8`, `get_auto_9`.
- Macro/configuration surface: `RTYPE=TYPE`, `TRACE=(STRING, NUM)						\`, `FAIL_FORMAT="%ld"`, `FAIL_CAST=(X) ((long)(X))`, `FAIL=(EXP, GOT)							\`, `TRACE=(STRING, NUM)`, `FAIL=(EXP, GOT) abort ()`.
- Local typedefs and vector aliases: `typedef RTYPE (*auto_func_type) (vector TYPE);`; `typedef void (*store_func_type) (RTYPE *, vector TYPE);`; `typedef RTYPE (*pointer_func_type) (vector TYPE *);`; `typedef RTYPE (*indexed_func_type) (vector TYPE *, size_t);`; `typedef RTYPE (*pointer_func_type) (vector TYPE *);`; `typedef RTYPE (*static_func_type) (void);`.
- Global/static data used by the test: `static vector TYPE s;`; `vector TYPE g;`; `vector TYPE x = INITIAL;`; `vector TYPE *p, *p2, a, y;`; `vector TYPE z[2];`.
- Dispatch tables such as `get_auto_const`, `get_store_const`, `get_pointer_const`, `get_indexed_const`, `get_ptr_plus1_const`, `get_static_const`, and `get_global_const` map constant indices to dedicated helper functions so the harness can compare constant-index lowering against variable-index lowering.

## Control Flow
The header defines families of helpers for each access mode: `get_auto_*` compares constant versus variable register extraction, `get_store_*` checks store destinations, `get_pointer_*` and `get_indexed_*` cover memory-origin vectors, `get_ptr_plus1_*` stresses constant-offset addressing, and `get_static_*`/`get_global_*` exercise named storage. The header-defined `main` seeds one canonical vector through `deoptimize` helpers, runs every helper family, and aborts on the first mismatch.

## Dependencies
- Headers included directly by this file: `stdlib.h`, `stddef.h`, `altivec.h`, `stdio.h`.

## Integration Points
It integrates directly with the PowerPC Altivec/VSX builtin surface declared by `altivec.h`. The DejaGNU directives embedded in comments are part of the integration contract: GCC must compile or run the file under the requested CPU/feature set, and the testsuite harness interprets the final scan directives as pass/fail conditions.

## Risks
Because shared headers hide most of the behavior, a local change can silently affect many sibling tests at once.

## Test/Build Signals
- No DejaGNU directives were parsed from the file.
