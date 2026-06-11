# Research: sources/bpf-next/lib/tests/test_linear_ranges.c

Source group: `group-003987-0417c2c8ad09`
Grouped report: `Docs/researches/groups/group-003987-0417c2c8ad09_research.md`

## `sources/bpf-next/lib/tests/test_linear_ranges.c`
Purpose: KUnit checks for `linear_range` helpers using two hand-crafted selector/value ranges. It verifies selector-to-value, value-to-selector (high/low), and total cardinality.

Important symbols/config: test fixtures are built with `LINEAR_RANGE(...)` into `testr[]`; range metadata macros keep expected values explicit. Functions under test are `linear_range_get_value_array()`, `linear_range_get_selector_high()`, `linear_range_get_selector_low_array()`, and `linear_range_values_in_range_array()`.

Dependencies/integration: depends only on `<linux/linear_range.h>` and KUnit. It acts as a focused contract check for drivers that encode voltage/current/etc. tables as linear ranges.

Risks/study notes: coverage is intentionally selective rather than exhaustive, matching the long comment’s philosophy. Boundary behavior matters most here: below-min, above-max, and “found=false but return 0” semantics.
