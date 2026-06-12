# Research: sources/gcc/contrib/header-tools/gcc-order-headers

## Purpose
This tool rewrites GCC source files so their header includes follow a canonical order and redundant includes are removed when they are already provided indirectly.

## Important APIs/data structures
The script’s core data are the `order` seed list of canonical GCC headers, `exclude_special`, `exclude_processing`, `includes`, `dups`, and `master_list`. Major functions are `create_master_list`, `process_known_dups`, `indirectly_included`, `get_new_order`, and `process_one`. It uses `headerutils.process_ii_src` to preserve original include lines.

## Control flow
It first parses options, ensures it is run from a GCC source directory containing `coretypes.h`, and builds a graph of known header-to-header inclusions by recursively scanning the canonical seed headers. It then derives a desired master order. For each target file, it gathers direct includes, rejects files with conditional includes unless `-i` is supplied, walks the include graph reachable from that file, computes a new canonical order, rewrites the include block, and saves the original as `.bak` if anything changed.

## Dependencies
Depends heavily on `headerutils.py`, the GCC source-tree layout, and actual header files being present. It reads and writes source files directly.

## Integration points
Often a preparatory normalization step before `reduce-headers`. It encodes GCC-specific include-order policy, including special handling for `diagnostic.h` and build-generated `tm.h`.

## Risks
Conditional includes and multiline comments can block safe rewriting. The algorithm is heuristic and basename-centric, so duplicate basenames in different directories can confuse ownership. It modifies files in place.

## Test/build signals
Success is a list of changed filenames plus `.bak` backups. Failure cases are explicit messages about conditionals or comment structures that make reordering unsafe.
