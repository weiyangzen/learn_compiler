# Research: sources/coccinelle/python/pycocci.mli

## Purpose
Defines the common public interface for Coccinelle’s Python scripting bridge.

## Important APIs/Data Structures
Exports initialization and capability state (`python_support`, `initialised`, `py_isinitialized`, `py_finalize`), environment setup (`build_classes`, `construct_variables`, `construct_script_variables`, `set_coccifile`), script execution (`pyrun_simplestring`, `run`), match control flags (`inc_match`, `exited`), data exchange (`retrieve_script_variables`, `pickle_variable`, `unpickle_variable`), query helpers (`run_constraint`, `run_fresh_id`), and `flush_stdout_and_stderr`.

## Control Flow
The interface itself has no logic, but it segments the bridge into lifecycle management, variable marshaling, script execution, and query-style helpers.

## Dependencies
Depends on `Ast_cocci` and `Ast_c` types for metavariable bindings and script positions.

## Integration Points
Acts as the stable contract implemented by either `yes_pycocci.ml` or `no_pycocci.ml`, allowing the rest of Coccinelle to use Python features conditionally.

## Risks
The broad interface exposes many side-effectful operations and mutable refs, so it is easy for callers to depend on undocumented ordering requirements.

## Test/Build Signals
Compilation across both enabled and disabled Python configurations is the main build signal. Runtime tests should cover initialization, variable marshaling, and query execution.
