# Research: sources/dtc/tests/truncated_memrsv.c

## Purpose
This test validates libfdt behavior when the memory-reservation map is truncated after a valid first entry. It confirms that readers can still access the complete first reservation while correctly rejecting enumeration and rewrite operations that require a complete map terminator.

## Important APIs/data structures
- Uses libfdt entry points `fdt_check_header`, `fdt_num_mem_rsv`, `fdt_get_mem_rsv`, and `fdt_open_into`.
- Uses test helpers `test_init`, `FAIL`, `PASS`, and `xmalloc`.
- Relies on the `truncated_memrsv` blob and expected address/size constants from `testdata.h`.

## Control flow
- Initializes the test harness.
- Verifies the blob header is otherwise valid.
- Checks that counting reserve entries returns `-FDT_ERR_TRUNCATED`.
- Confirms the first entry can still be read and matches the expected fixture values.
- Confirms index `1` returns `-FDT_ERR_BADOFFSET`.
- Confirms `fdt_open_into` refuses to normalize/copy the broken blob.

## Dependencies
- Depends on libfdt error-code semantics.
- Depends on the assembly fixture from `trees.S`.

## Integration points
- Covers the contract between low-level reserve-map traversal and higher-level rewrite/copy operations.
- Documents that partial reserve maps may still expose already-complete entries.

## Risks
- The test assumes a specific distinction between `TRUNCATED` and `BADOFFSET`; library changes in error taxonomy could break it.
- It exercises only one truncated layout, so other malformed reserve-map shapes are not covered here.

## Test/build signals
- `PASS()`-style single-case main indicates this is part of an automated negative-test suite.
- The explicit `SPACE` buffer and `fdt_open_into` call show the test also guards rewrite paths, not just readers.
