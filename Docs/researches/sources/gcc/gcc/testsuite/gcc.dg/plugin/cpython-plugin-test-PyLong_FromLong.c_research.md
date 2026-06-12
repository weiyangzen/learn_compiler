# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/cpython-plugin-test-PyLong_FromLong.c

## Purpose
Exercises the CPython analyzer plugin on `PyLong_FromLong`, focusing on exact-type facts, initial reference counts, and leak/refcount mismatches.

## Important APIs/Data Structures
- Key callable symbols: `test_PyLong_New`, `__analyzer_eval`, `__analyzer_dump_path`, `test_PyLong_New_2`, `Py_INCREF`.
- Relevant macros/directives: `PY_SSIZE_T_CLEAN`.

## Control Flow
The code follows small CPython API call chains so the analyzer plugin can infer reference counts, exact object types, leaks, and null misuse across success and failure branches.

## Dependencies
- Source-level dependencies: `#include <Python.h>`, `#include "../analyzer/analyzer-decls.h"`.
- Key harness options: `-fanalyzer`.
- Harness prerequisites: `/* { dg-require-effective-target analyzer } */`; `/* { dg-require-python-h "" } */`.

## Integration Points
- Integration point: this TU is meaningful only when compiled with the matching plugin or diagnostic output mode requested by its `dg-options`.

## Risks
- The test is brittle with respect to diagnostic wording, caret placement, and note ordering; seemingly harmless message refactors can break it.
- Coverage is target-dependent, so a change in effective-target logic can hide or surface failures without any source change.
- The source often does very little by itself; failures may come from plugin registration, output serialization, or test harness post-processing rather than C semantics.

## Test/Build Signals
- Harness mode: `compile`.
- Inline expectations: 4 warnings, 1 note/message checks.
