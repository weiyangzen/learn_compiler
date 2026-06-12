# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/gil.h

## Purpose
- Provides a reduced CPython macro and type model used by `gil-1.c`.
- The header encodes only enough thread-state and reference-count behavior for analyzer tests.

## Important APIs/Data Structures
- Important APIs are `PyEval_SaveThread`, `PyEval_RestoreThread`, `Py_BEGIN_ALLOW_THREADS`, `Py_END_ALLOW_THREADS`, `Py_INCREF`, and `Py_DECREF`.
- Important data structures are the opaque `PyThreadState` type and the trimmed `PyObject` struct containing only `ob_refcnt`.

## Control Flow
- Including the header expands thread-release macros into save/restore calls and expands reference-count macros into direct increments, decrements, and `_Py_Dealloc` calls.
- There is no independent control flow in the header; behavior appears only when consumer source expands the macros.

## Dependencies
- Depends only on C macro expansion and the declarations introduced here.
- Avoids real CPython headers so the tests remain self-contained inside the GCC testsuite.

## Integration Points
- Direct listed consumer is `gil-1.c`.
- Conceptually bridges CPython threading idioms into GCC analyzer tests without requiring the CPython build environment.

## Risks
- Because it is a simplified model, it can diverge from real CPython semantics outside the scenarios under test.
- Macro-shape changes here can materially alter analyzer state tracking in `gil-1.c`.

## Test/Build Signals
- The header has no build directives of its own; validation comes indirectly through `gil-1.c`.
- The strongest signal of correctness is that `gil-1.c` expands these macros into the expected analyzer traces.
