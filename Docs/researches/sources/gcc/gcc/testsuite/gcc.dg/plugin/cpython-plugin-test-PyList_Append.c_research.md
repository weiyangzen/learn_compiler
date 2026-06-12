# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/cpython-plugin-test-PyList_Append.c

## Purpose
Exercises the CPython analyzer plugin on list append behavior, reference-count transitions, null handling, and leak detection.

## Important APIs/Data Structures
- Key callable symbols: `test_PyListAppend`, `PyList_Append`, `test_PyListAppend_2`, `__analyzer_eval`, `test_PyListAppend_3`, `test_PyListAppend_4`, `test_PyListAppend_5`, `test_PyListAppend_6`.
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
- Inline expectations: 8 warnings.
