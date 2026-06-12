# Research: sources/dtc/tests/truncated_property.c

## Purpose
This file is a focused regression test for a property record whose header advertises payload bytes that are not actually present in the structure block. It ensures libfdt reports structural corruption rather than returning a bogus property pointer.

## Important APIs/data structures
- Uses `fdt_getprop` to fetch property data from node offset `0`.
- Uses `vg_prepare_blob` to prepare the fixture for memory-checking tools before access.
- Uses `fdt_strerror` and `-FDT_ERR_BADSTRUCTURE` for error validation.

## Control flow
- Initializes the harness and prepares the binary blob.
- Calls `fdt_getprop(fdt, 0, "truncated", &len)`.
- Fails if a property pointer is returned.
- Fails if the returned error code is anything other than `-FDT_ERR_BADSTRUCTURE`.

## Dependencies
- Depends on libfdt property parsing.
- Depends on the `truncated_property` symbol assembled in `trees.S`.
- Depends on the test harness macros from `tests.h`.

## Integration points
- Validates the structure-block parser used by many higher-level libfdt property helpers.
- Encodes the expected distinction between malformed structure data and simple missing properties.

## Risks
- Only the read path is covered; mutation helpers are not exercised here.
- The test is narrowly scoped to a root-node property lookup and does not probe iteration behavior after corruption.

## Test/build signals
- `vg_prepare_blob` suggests this test was written with sanitizer or Valgrind-style safety verification in mind.
- The tiny main function and strict error assertion mark it as a regression guard for a previously observed parser bug.
