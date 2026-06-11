# Research: sources/babeltrace/src/lib/graph/mip.c

Source group: `group-000024-caf229d29fda`
Grouped report: `Docs/researches/groups/group-000024-caf229d29fda_research.md`

## `sources/babeltrace/src/lib/graph/mip.c`
Purpose: computes the greatest operative Message Interchange Protocol version supported across a component descriptor set, optionally constrained by a caller restriction set. Important symbols are `MAX_MIP_VERSION`, `get_supported_mip_version_ranges()`, `find_greatest_compatible_mip_version()`, and exported `bt_get_greatest_operative_mip_version*_...()`. Dependencies: component-class method tables, component descriptor sets, unsigned integer range sets, and logging/error-status utilities; integration role is negotiation before graph/component instantiation. Risks/study notes: the algorithm hardcodes versions `0..1`, so extending MIP requires updating `MAX_MIP_VERSION` and related loops; user component classes must return at least one range on `OK`, which is enforced post-call.
