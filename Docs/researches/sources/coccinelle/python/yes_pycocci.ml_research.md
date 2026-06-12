# Research: sources/coccinelle/python/yes_pycocci.ml

## Purpose
Implements the full OCaml-to-Python bridge used by Coccinelle’s Python scripting feature. It initializes the interpreter, exposes Coccinelle services to Python, marshals metavariables, runs embedded scripts, and retrieves results.

## Important APIs/Data Structures
Key public state includes `python_support`, `initialised`, `coccinelle_module`, `cocci_file_name`, `module_map`, `inc_match`, `exited`, and `added_variables`. Major APIs are `pycocci_init`, `build_classes`, `construct_variables`, `construct_script_variables`, `retrieve_script_variables`, `pyrun_simplestring`, `run`, `run_constraint`, `run_fresh_id`, `pickle_variable`, `unpickle_variable`, and `flush_stdout_and_stderr`.

## Control Flow
Initialization starts in `pycocci_init`, which adjusts `PYTHONPATH`, initializes Python if needed, creates the `coccinelle` module, loads support modules, registers the `Cocci` Python class and OCaml-backed methods, and sets up capsule-based wrapping for AST values. Later, `build_classes` resets per-run state, `construct_variables` projects OCaml bindings into Python objects, `run` executes Python code with error decoration, and query helpers execute small scripts that store results in `coccinelle.result` before converting them back.

## Dependencies
Opens `Ast_c`, `Common`, and `Pycocci_aux`; depends on the `Py` OCaml bindings, `Coccilib`, `Iteration`, `Flag`, `Cocciconfig`, `Unix`, and GC/runtime support.

## Integration Points
This module is the operational implementation behind `pycocci.mli`. It integrates with Python modules under `coccilib`, with OCaml metavariable bindings, and with iteration support through `Iteration.add_pending_instance`.

## Risks
The bridge is stateful and global, so ordering bugs or stale interpreter state can be hard to isolate. Error handling mostly wraps Python exceptions into generic `Failure`, optional dependencies are assumed after initialization, and marshaling logic is tightly coupled to current binding variants and helper class names.

## Test/Build Signals
Successful compilation against `pyml`-style bindings is the first signal. Stronger validation requires runtime tests for initialization, variable construction, script execution, exception reporting, query helpers, and interpreter finalization.
