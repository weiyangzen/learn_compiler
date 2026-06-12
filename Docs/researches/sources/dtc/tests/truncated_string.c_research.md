# Research: sources/dtc/tests/truncated_string.c

## Purpose
This test checks libfdt string-table robustness. It verifies that valid property-name strings remain readable, that a deliberately truncated name reference is rejected with `-FDT_ERR_TRUNCATED`, and that shrinking the strings section can retroactively invalidate formerly good references.

## Important APIs/data structures
- Uses `fdt_first_property_offset`, `fdt_next_property_offset`, and `fdt_get_property_by_offset` to walk properties.
- Uses `fdt_get_string` to resolve string-table offsets.
- Uses `fdt_set_size_dt_strings` to simulate strings-section truncation in-place.
- Accesses `struct fdt_property` fields via `fdt32_to_cpu`.

## Control flow
- Prepares the fixture blob, then locates two root properties.
- Validates the first property has zero-length data and resolves its name string `"good"` successfully.
- Validates the second property has zero-length data but its name offset points into a truncated string and returns `-FDT_ERR_TRUNCATED`.
- Shrinks the strings block to cut off the formerly valid string and confirms the same error now occurs on the first property too.

## Dependencies
- Depends on the `truncated_string` fixture from `trees.S`.
- Depends on libfdt property iteration and string-table helpers.

## Integration points
- Exercises the link between structure-block property headers and the strings section.
- Helps protect all API paths that dereference `nameoff` into the shared string table.

## Risks
- Assumes property ordering in the fixture remains stable.
- Covers string lookup but not all APIs that may cache or reuse name pointers.

## Test/build signals
- The test has both positive and negative assertions in one fixture, which makes it useful as a targeted regression case.
- Use of `fdt_set_size_dt_strings` shows the suite intentionally mutates blobs to probe boundary conditions.
