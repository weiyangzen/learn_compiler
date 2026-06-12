# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/analyzer_cpython_plugin.cc

## Purpose
Implements a `-fanalyzer` plugin that teaches the analyzer about a subset of the CPython C API, especially object construction, list append semantics, and reference-count invariants.

## Important APIs/Data Structures
- Analyzer/plugin classes: `api`, `pyobj_init_fail`, `refcnt_mismatch`, `kf_analyzer_cpython_dump_refcounts`, `kf_PyList_Append`, `realloc_failure`, `realloc_success_no_move`, `realloc_success_move`, `kf_PyList_New`, `success`.
- Types/classes: `_longobject`, `_PyLongValue`, `plugin_name_args`, `plugin_gcc_version`, `within`, `api`, `pyobj_init_fail`, `refcnt_mismatch`.
- Key callable symbols: `get_field_by_name`, `gcc_assert`, `inform`, `init_from_stashed_types`, `get_type_PyObject`, `get_field_PyObject_ob_refcnt`, `get_field_PyObject_ob_type`, `get_type_PyObject_ptr`, `get_type_PyObject_ptr_ptr`, `get_type_PyVarObject`.
- The `api` cache stashes CPython type and global declarations, and known-function handlers model `PyList_Append`, `PyList_New`, `PyLong_FromLong`, and a refcount dump hook.

## Control Flow
During translation-unit completion the subscriber stashes CPython declarations, during analyzer initialization it resolves those declarations and registers known-function models, and on frame-pop it runs a refcount consistency check over old/new analyzer models.

## Dependencies
- Source-level dependencies: `#include "analyzer/common.h"`, `#include "gcc-plugin.h"`, `#include "tree.h"`, `#include "function.h"`, `#include "basic-block.h"`, `#include "gimple.h"`, `#include "gimple-iterator.h"`, `#include "diagnostic-core.h"`.
- Key harness options: `-g`.

## Integration Points
- Integration point: GCC plugin loading plus the analyzer event channel or pass manager, depending on the file.

## Risks
- These plugins depend on GCC internal APIs and analyzer internals, so refactors in region models, event channels, or pass names can invalidate the test quickly.

## Test/Build Signals
- Harness mode: `compile`.
