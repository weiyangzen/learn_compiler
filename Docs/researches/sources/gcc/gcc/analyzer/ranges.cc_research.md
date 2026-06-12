# Research: sources/gcc/gcc/analyzer/ranges.cc

## Purpose
`ranges.cc` implements symbolic byte offsets and symbolic byte ranges, giving the analyzer a compact way to reason about byte-based extents even when the start or size is symbolic.

## Important APIs/data structures
- `symbolic_byte_offset`: wrapper around an `svalue*` representing a byte count.
- `symbolic_byte_range`: pair of symbolic byte offsets for start and size.
- Key methods:
  - construction from integers, `region_offset`, or explicit `svalue*`,
  - dumping/JSON conversion,
  - `empty_p`,
  - `get_last_byte_offset`,
  - `get_next_byte_offset`,
  - `intersection`.

## Control flow
- Construction from `region_offset` canonicalizes concrete bit offsets into byte-count constants and otherwise reuses the symbolic byte offset already embedded in the region offset.
- `dump_to_pp` prints either `empty`, a single-byte description, or an inclusive byte range.
- `intersection` follows a three-valued logic:
  1. empty ranges never intersect,
  2. unknown sizes can still yield `true` for equal starts or `unknown` otherwise,
  3. otherwise it compares last/start offsets with the region model's constraint evaluator to determine disjointness or uncertainty.
- The logic prefers `tristate::TS_UNKNOWN` rather than overcommitting when constraints are insufficient.

## Dependencies
- Uses analyzer core types from `store.h`, `region-model.h`, and `constraint-manager.h`.
- Pulls in analyzer selftest support.

## Integration points
- Suitable for byte-range overlap reasoning in the store/region-model layer.
- Uses the region model's symbolic arithmetic (`get_or_create_binop`) and condition evaluation, so it naturally composes with existing constraint state.

## Risks
- Byte-only reasoning assumes offsets are byte-aligned when converting from concrete bit offsets.
- Intersection precision depends entirely on available constraints; symbolic cases can remain unknown even when a human can infer more.
- The selftest comments already document a known precision limitation around unsigned arithmetic and `x - 1`.

## Test/build signals
- Includes local selftests covering concrete and symbolic intersections, empty ranges, and arithmetic-derived endpoints.
- Built only when `ENABLE_ANALYZER` is active.
