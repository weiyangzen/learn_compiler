# Research: sources/gcc/contrib/mdcompact/mdcompact-testsuite.el

## Purpose
Defines batch ERT tests for the `mdcompact` Emacs package that rewrites GCC machine-description patterns into a compact syntax.

## Important APIs/Data Structures
`mdcompat-test-directory` locates `tests/` beside the file. `mdcompat-test-run` loads an input `.md`, runs `mdcomp-run-at-point`, and compares the buffer to the matching `.out` file. `mdcompat-gen-tests` macro generates one `ert-deftest` per discovered `.md` input.

## Control Flow
When loaded in batch mode, the file requires `mdcompact` and `ert`, expands `mdcompat-gen-tests`, and registers all tests. Each test uses temporary buffers for both actual and expected content, then asserts byte-for-byte equality.

## Dependencies
Requires Emacs 29+, `ert`, `cl-loop`, and the sibling `mdcompact.el`. It expects a `tests/` directory populated with `.md` and `.md.out` fixtures.

## Integration Points
This is the regression harness for the directory-rewrite tool. The header comment documents the intended invocation: `emacs -batch -l mdcompact.el -l mdcompact-testsuite.el -f ert-run-tests-batch-and-exit`.

## Risks
Coverage is fixture-driven, so unrepresented MD syntax changes can still break production use. The tests assert exact textual output, making them sensitive to formatting drift even when semantics are preserved.

## Test/Build Signals
This file is itself the test signal for `mdcompact.el`. Success is a clean ERT batch run over all generated test cases.
