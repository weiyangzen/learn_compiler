# Research: sources/dtc/tests/pylibfdt_tests.py

## Purpose
Implements the Python-side regression suite for pylibfdt. It validates read-only, mutable, and sequential-write bindings, error-to-exception translation, typed property accessors, node/property traversal, overlay-adjacent lookup helpers, and object construction/resizing semantics.

## Important APIs/Data Structures
- Test classes are `PyLibfdtBasicTests`, `PyLibfdtSwTests`, and `PyLibfdtRoTests`.
- Helper functions `get_err()` and `_ReadFdt()` centralize error-message formatting and fixture loading.
- Important imported binding types/constants are `Fdt`, `FdtSw`, `FdtException`, `QUIET_NOTFOUND`, and `QUIET_ALL`.
- The defined test methods include `get_err()`, `_ReadFdt()`, `setUp()`, `GetPropList()`, `GetSubnodes()`, `testImport()`, `testBadFdt()`, `testSubnodeOffset()`, `testPathOffset()`, `testPropertyOffset()`, `testPropertyOffsetExceptions()`, `testGetName()`, `testGetPropertyByOffset()`, `testGetProp()`, `testStrError()`, `testNextNodeOffset()`, `testFirstNextSubnodeOffset()`, `testFirstNextSubnodeOffsetExceptions()`, `testDeleteProperty()`, `testHeader()`.

## Control Flow
- Uses `unittest` discovery/execution, with each `setUp()` loading the relevant DTB fixtures into binding objects.
- Basic tests exercise lookup, traversal, property decoding, mutation, reserve-map access, resize/pack behavior, and exception handling.
- Sequential-write tests construct a tree incrementally with `FdtSw`, convert it to `Fdt`, then re-read the resulting structure to validate round-trip semantics.
- Read-only tests do a smaller sanity pass over `FdtRo` to confirm the restricted wrapper still exposes expected access methods.

## Dependencies
- Imports `libfdt` from `../pylibfdt`, plus Python stdlib modules `struct`, `sys`, `types`, and `unittest`.
- Depends on fixture DTBs such as `test_tree1.dtb`, `test_props.dtb`, and `aliases.dtb` being present in the working directory.

## Integration Points
- `run_tests.sh` launches this file explicitly via the configured `PYTHON` interpreter and captures stderr to determine success.
- The file mirrors many C-side tests conceptually, giving cross-language coverage for the same underlying libfdt semantics.

## Risks
- Many assertions use exact exception codes and string-conversion behavior, so binding API changes or error-normalization changes can break the suite quickly.
- Fixture-dependent offsets and header sizes are hard-coded in some assertions, so fixture regeneration must preserve or intentionally update those constants.

## Test/Build Signals
- invoked directly from `tests/run_tests.sh`.
- Acts as a `unittest` entry point and is launched by `run_tests.sh` under the configured `PYTHON` interpreter.
