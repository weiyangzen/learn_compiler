# Research: sources/dtc/tests/unterminated_memrsv.c

## Purpose
This regression test checks libfdt behavior when the reserve-map list never reaches the mandatory zero terminator. It verifies that read access to the first complete entry still works, while count, add, delete, and copy operations all fail with truncation errors.

## Important APIs/data structures
- Uses `fdt_num_mem_rsv`, `fdt_get_mem_rsv`, `fdt_add_mem_rsv`, `fdt_del_mem_rsv`, and `fdt_open_into`.
- Uses `xmalloc` for scratch buffer allocation and harness macros for verdict handling.
- Reads expected first-entry values from `testdata.h`.

## Control flow
- Validates the header first.
- Checks `fdt_num_mem_rsv()` reports `-FDT_ERR_TRUNCATED`.
- Confirms entry `0` can still be read and matches the expected tuple.
- Confirms both mutation operations (`add` and `del`) reject the malformed map.
- Confirms `fdt_open_into()` also rejects the blob.

## Dependencies
- Depends on `unterminated_memrsv` from `trees.S`.
- Depends on libfdt reserve-map traversal and mutation semantics.

## Integration points
- Exercises the same malformed fixture across read, mutation, and copy APIs.
- Guards callers that might otherwise treat a missing terminator as an empty tail.

## Risks
- Like the sibling truncated test, this covers one malformed topology and not all reserve-map corruptions.
- The test assumes the library intentionally permits reading the first complete entry even when later structure is invalid.

## Test/build signals
- Presence of both `fdt_add_mem_rsv` and `fdt_del_mem_rsv` makes this a broader regression than a pure reader test.
- The Red Hat attribution in the header suggests this originated from a concrete security or robustness report.
