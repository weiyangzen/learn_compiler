# Research: sources/coccinelle/python/no_pycocci.ml

## Purpose
Implements the stubbed Python integration layer used when Coccinelle is compiled without Python support.

## Important APIs/Data Structures
Defines the same public names as the real implementation, including `python_support`, `initialised`, `set_coccifile`, `build_classes`, `construct_variables`, `run_constraint`, and `flush_stdout_and_stderr`. Most functions fail with the shared `errmsg`.

## Control Flow
Almost every entry point immediately raises `failwith errmsg`, making unsupported Python usage fail fast. A few functions only update local state, such as `pycocci_init` setting `initialised := true` and `set_coccifile` recording the semantic patch filename.

## Dependencies
Opens `Ast_c`, `Common`, and `Pycocci_aux`, and defines `StringMap` for interface compatibility.

## Integration Points
This module substitutes for `yes_pycocci.ml` behind the shared `pycocci` interface when the build disables Python support.

## Risks
The stub preserves signatures but not behavior, so callers must check `python_support` or risk runtime failures. Some exposed values like `initialised` can suggest partial readiness even though execution is unsupported.

## Test/Build Signals
Compilation confirms interface compatibility with the enabled implementation. A useful behavioral test is verifying that Python-dependent entry points fail with the documented error message.
