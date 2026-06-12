# Research: sources/coccinelle/bundles/pyml/pyml-current/numpy_tests.ml

## Purpose

`numpy_tests.ml` is the focused regression suite for pyml's NumPy interoperability layer. It checks that OCaml bigarrays can be exposed to Python as NumPy arrays without copying, that NumPy arrays can be viewed as OCaml bigarrays with the expected kind and layout, and that invalid conversions fail predictably.

## Important APIs and Data Structures

- `Pyml_tests_common.add_test` registers each test case and provides the `Passed` or `Disabled` result protocol.
- `Py.Import.try_import_module "numpy"` is used as the availability gate, preventing false failures on environments without NumPy.
- `Numpy.of_bigarray`, `Numpy.to_bigarray`, `Numpy.to_bigarray_k`, `Numpy.compare_kind`, `Numpy.compare_layout`, and `Numpy.check_kind_and_layout` are the main APIs under test.
- OCaml bigarray constructors and accessors are used as the reference data model: `Bigarray.Array1.of_array`, `Bigarray.Array2.of_array`, `Bigarray.genarray_of_array{1,2}`, and the corresponding getters.
- Embedded Python snippets executed through `Py.Run.simple_string` act as the integration harness for cross-language mutation checks.

## Control Flow

1. Each test first probes for NumPy. If import fails, the test returns `Disabled "numpy is not available"` instead of failing.
2. `of_bigarray` and `of_bigarray2` create OCaml bigarrays, convert them with `Numpy.of_bigarray`, publish the resulting Python object into a temporary module, and run Python assertions plus in-place writes. The OCaml side then asserts the bigarray observed those writes, proving shared storage.
3. `to_bigarray` and `to_bigarray2` register an OCaml callback into Python, construct NumPy arrays in Python, pass them back to OCaml, and assert dimensions plus element values after conversion through `Numpy.to_bigarray`.
4. `to_bigarray invalid type` verifies guardrails by asserting `Invalid_argument` for non-array Python values, kind mismatches, and layout mismatches, while still checking that a matching array converts successfully.
5. `to_bigarray_k` exercises the callback-style API that returns a record containing `kind`, `layout`, and `array`, then validates both the metadata comparison helpers and the optional strict checker.
6. The file ends by invoking `Pyml_tests_common.main ()` when not in the interactive toplevel.

## Dependencies

- The test harness depends on `Pyml_tests_common` for registration and execution.
- It uses pyml's runtime and module APIs (`Py.Import`, `Py.Module`, `Py.Callable`, `Py.Run`, `Py.none`) plus the external `Numpy` module implemented elsewhere in the bundle.
- It relies on OCaml `Bigarray` and `Stdcompat.Float` support, notably for NaN-sensitive assertions.
- Successful execution requires a Python environment with the `numpy` package installed.

## Integration Points

- This file is the clearest executable specification for the NumPy bridge implemented partly in C stubs and partly in the OCaml pyml surface.
- It validates both directions of sharing: OCaml-origin bigarray to Python NumPy array and Python-origin NumPy array to OCaml bigarray view.
- The `to_bigarray_k` test demonstrates that the API is intended to support dynamic inspection of element kind and memory layout before accepting a buffer.

## Risks

- Coverage is intentionally narrow. The suite exercises only a small set of dtypes (`float64`, `float32`, `nativeint`) and C layout, so unsupported or edge layouts are mostly validated by rejection behavior rather than positive tests.
- The tests depend on exact `Invalid_argument` behavior for some failure modes, which couples them to the OCaml wrapper's exception mapping rather than only to observable conversion failure.
- Python snippets are embedded as strings, so syntax or behavioral drift in those strings is only caught at runtime.
- The tests assume NumPy conversion yields mutable shared buffers; environments with ABI or buffer-model mismatches would fail here even if basic importing works.

## Test and Build Signals

- Test titles provide direct signals in the harness output: `of_bigarray`, `of_bigarray2`, `to_bigarray`, `to_bigarray2`, `to_bigarray invalid type`, and `to_bigarray_k`.
- A disabled result explicitly signals missing runtime dependency rather than a library defect: `"numpy is not available"`.
- Positive signals include post-mutation equality checks on OCaml bigarrays and Python-side shape/value assertions via `numpy.testing.assert_almost_equal`.
- Negative-path signals are `Invalid_argument` exceptions for mismatched object type, dtype, or layout.
