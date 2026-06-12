# Research: sources/distcc/src/stringmap.c

## Purpose
Loads a line-based string mapping file into memory and performs suffix-based lookups, primarily for compiler command remapping/whitelisting.

## Important APIs/data structures
- `stringmap_load()` reads each line, stores the full string as `value`, and computes a trailing-path-component `key`.
- `stringmap_lookup()` applies the same trailing-word extraction to the query string and scans for a matching key.
- The active map structure is `stringmap_t` from `stringmap.h`.

## Control flow
Load time happens in two passes: count lines, allocate the map array, then rewind and fill entries. For each string, the code strips a trailing newline and walks backward through `/` separators until it has skipped `numFinalWordsToMatch` components. Lookup repeats the same suffix extraction and then performs a linear search over all entries.

## Dependencies
Only depends on standard libc and the local `stringmap.h` type definition.

## Integration points
`serve.c` uses this module to support `DISTCC_CMDLIST`, allowing compiler invocations to be remapped or restricted based on the trailing path words.

## Risks
There is no destructor, so loaded maps are effectively process-lifetime allocations. Lookup is O(n) and raw `/`-byte based, with an explicit comment that UTF-8 path semantics are unsupported. Duplicate keys are not resolved specially; the first matching entry in scan order wins.

## Test/build signals
The file contains a disabled self-test block with sample cases, which is the clearest built-in validation signal. In production, correct `DISTCC_CMDLIST` behavior is the practical test.
