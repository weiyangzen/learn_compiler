# Research: sources/gcc/gcc/analyzer/bounds-checking.cc

## Purpose
This file implements analyzer diagnostics for out-of-bounds memory accesses and the `region_model` routines that detect them. It covers concrete and symbolic overflows, over-reads, underwrites, and under-reads, plus diagnostic notes, diagrams, and SARIF properties.

## Important APIs/Data Structures
- Diagnostic class hierarchy rooted at `out_of_bounds : pending_diagnostic`.
- Concrete subclasses:
  - `concrete_buffer_overflow`
  - `concrete_buffer_over_read`
  - `concrete_buffer_underwrite`
  - `concrete_buffer_under_read`
- Symbolic subclasses:
  - `symbolic_buffer_overflow`
  - `symbolic_buffer_over_read`
- Helper classes/functions:
  - `oob_region_creation_event_capacity`
  - `strip_types(const svalue *, region_model_manager &)`
  - `maybe_get_integer_cst_tree`
- Region-model entrypoints:
  - `region_model::check_symbolic_bounds`
  - `region_model::check_region_bounds`

## Control Flow
- `check_region_bounds` computes the accessed region’s base region, offset, accessed bit size, and capacity.
- If the base region, offset, or access size is symbolic, it routes to `check_symbolic_bounds`.
- `check_symbolic_bounds` normalizes types away, forms `next_byte = offset + size`, and warns if `next_byte > capacity`.
- For concrete accesses, `check_region_bounds` first detects reads/writes before byte zero, then detects accesses beyond the concrete end bound.
- The pending-diagnostic subclasses tailor:
  - warning kind and CWE
  - final event wording
  - SARIF properties
  - optional array-subscript notes
  - optional access diagrams

## Dependencies
- `region_model`, `region`, `svalue`, `bit_range`, `byte_range`, and memory-space abstractions.
- Diagnostic infrastructure including `pending_diagnostic`, `checker_path`, SARIF sink, diagrams, and text-art themes.
- Analyzer access-diagram rendering helpers.

## Integration Points
- `region_model` calls here when validating read/write accesses on regions.
- `checker_path` region-creation events are customized so OOB diagnostics can refer back to capacity events.
- Diagnostic emission can attach SARIF properties and rendered diagrams to end-user warnings.

## Risks
- Symbolic reasoning currently depends on a fairly direct inequality check; more complex symbolic relations may evade precise reporting.
- `strip_types` intentionally erases type wrappers to compare symbolic sizes/offsets, which improves reasoning but may hide subtle type distinctions.
- Diagnostics are numerous and specialized; wording consistency and deduplication depend on the `pending_diagnostic` equality rules staying correct.
- Capacity notes and diagrams depend on successfully recovering representative trees and diagram themes.

## Test/Build Signals
- Compiled only with `ENABLE_ANALYZER`.
- Runtime warning classes map to explicit CWE identifiers, which is a strong semantic signal.
- Comments reference analyzer testcases such as `out-of-bounds-3.c`, indicating targeted regression coverage exists elsewhere in GCC.
