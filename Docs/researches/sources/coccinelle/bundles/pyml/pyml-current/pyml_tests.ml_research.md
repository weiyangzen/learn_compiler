# Research: sources/coccinelle/bundles/pyml/pyml-current/pyml_tests.ml

## Purpose
`pyml_tests.ml` is the functional regression suite for the bundled PyML runtime. It registers a large set of integration-style tests that validate Python initialization, value conversion, exception propagation, callback bridging, container APIs, file loading, iterator support, and optional NumPy/IPython behavior.

## Important APIs/Data Structures
- Repeated use of `Pyml_tests_common.add_test ~title ...` to enqueue tests.
- Heavy use of the high-level `Py` API surface:
  `Py.Run`, `Py.Module`, `Py.Import`, `Py.Class`, `Py.Capsule`, `Py.Err`, `Py.Traceback`, `Py.Tuple`, `Py.List`, `Py.Dict`, `Py.Set`, `Py.Iter`, `Py.Array`, `Py.Marshal`, `Py.Object`, `Py.String`, `Py.Int`, `Py.Long`, `Py.Float`, `Py.Bool`.
- Helper integration with `Pyutils.with_temp_file`, `Pyutils.with_stdin_from_string`, and `Pyml_tests_common.enable_only_on_unix`.
- Shared status protocol from `Pyml_tests_common.status` using `Passed`, `Failed`, and `Disabled`.

## Control Flow
- The file is a sequence of top-level `let () = ... add_test ...` registrations.
  Loading the module only constructs the queue of tests; it does not execute them immediately.
- Test execution happens only at the end:
  `if not !Sys.interactive then Pyml_tests_common.main ()`.
- The test set covers multiple behavioral clusters:
  initialization/version reporting,
  object/class/callback bridging,
  exception translation in both directions,
  file loading from filenames and channels,
  conversion failures,
  iterators and dictionaries,
  Unicode round-trips,
  interactive and IPython entry points,
  marshaling and serialization,
  list/array/set operations,
  optional NumPy array and crunch tests,
  attribute/dictionary lookup failure semantics.
- Several tests are conditional.
  Unix-only tests are wrapped with `enable_only_on_unix`, while IPython and NumPy tests first probe availability and return `Disabled` when absent.

## Dependencies
- `Pyml_tests_common` for registration, execution, and interpreter initialization.
- `Pyutils` for temporary files and stdin redirection.
- `Stdcompat` for float-array utilities used in NumPy tests.
- The bundled `Py` and `Pywrappers` runtime, plus an accessible Python runtime and optional third-party modules.

## Integration Points
- Serves as the strongest direct consumer of `pyml_stubs.c` behavior.
- Exercises container and callable semantics that must match both OCaml expectations and Python runtime behavior.
- The traceback test depends on Python version-specific behavior around traceback extraction and explicitly branches for Python 3.7+ and 3.11+.
- The NumPy tests validate zero-copy style sharing between OCaml float arrays and Python arrays.

## Risks
- Many tests are integration-heavy and can fail because of environment issues rather than logic regressions, especially library selection, debug builds, `IPython`, and `numpy`.
- Some expectations are version-sensitive.
  The traceback test, list `clear`, and capsule behavior are conditioned on Python major/minor differences.
- The file is broad but still not exhaustive for concurrency or long-lived lifecycle edge cases such as repeated finalization under load.

## Test/Build Signals
- This file is itself the main test signal for PyML in this bundle.
- Exit behavior is delegated to `Pyml_tests_common.main`, so a single failed test makes the process return a nonzero exit status.
- The presence of optional `Disabled` states indicates the suite is intended to run in heterogeneous environments, not only a fully provisioned developer machine.
