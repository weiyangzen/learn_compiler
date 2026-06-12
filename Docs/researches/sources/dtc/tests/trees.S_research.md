# Research: sources/dtc/tests/trees.S

## Purpose
This assembly fixture builds multiple Flat Device Tree blobs directly in `.data` so libfdt and dtc tests can exercise malformed and edge-case inputs without relying on a compiler or text parser. It defines both a canonical `test_tree1` blob and a set of intentionally broken blobs such as `truncated_property`, `truncated_string`, `truncated_memrsv`, and `unterminated_memrsv`.

## Important APIs/data structures
- Macro layer: `fdtlong`, `treehdr`, `rsvmape`, `prophdr`, `propu32`, `propu64`, `propstr`, `beginn`, `endn`, and `string`.
- Data layout mirrors DTB structure: header, reserve map, structure block, and strings block.
- Imported constants from `<fdt.h>` and `testdata.h` provide magic values, tags, phandle constants, and sample addresses.

## Control flow
- There is no runtime control flow; the assembler expands macros into fixed binary layouts.
- Each tree starts with `treehdr`, then emits reserve map entries, structure tokens, and string-table entries.
- Negative cases are encoded by omitting required bytes, truncating sections, or using invalid node/property names.

## Dependencies
- Depends on `<fdt.h>` token and header constants.
- Depends on `testdata.h` for known-good values consumed by C tests.

## Integration points
- C tests in this subset take addresses of exported symbols such as `truncated_property`, `truncated_string`, `truncated_memrsv`, and `unterminated_memrsv`.
- Serves as the shared binary fixture source behind multiple validation tests.

## Risks
- Hand-authored assembly can drift from DTB invariants silently if header offsets are miscomputed.
- Malformed fixtures are deliberate, so accidental reuse outside negative tests would be hazardous.
- Architecture-independent byte emission helps portability, but assembler syntax still assumes GNU-style macros.

## Test/build signals
- Presence of many named blobs shows this file is a central fixture generator for parser, string-table, and reserve-map failure tests.
- Exported global symbols are strong evidence that the build links these blobs directly into test executables.
