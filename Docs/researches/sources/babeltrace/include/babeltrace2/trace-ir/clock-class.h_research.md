# Research: sources/babeltrace/include/babeltrace2/trace-ir/clock-class.h

Source group: `group-000004-289344b2018c`
Grouped report: `Docs/researches/groups/group-000004-289344b2018c_research.md`

## `sources/babeltrace/include/babeltrace2/trace-ir/clock-class.h`

Purpose: public trace-IR metadata API for defining clock-class semantics used by streams and clock snapshots, including frequency/offset/origin/identity metadata and cycle-to-time conversion utilities.

Important symbols/configuration:
- Opaque type: `bt_clock_class`; constructor `bt_clock_class_create(bt_self_component *)`.
- Core mutable properties:
  - Frequency: `bt_clock_class_set/get_frequency()`.
  - Offset: `bt_clock_class_set/get_offset()` with split seconds/cycles representation.
  - Precision: `set_precision()`, deprecated `get_precision()`, newer `get_opt_precision()`.
  - Accuracy: `set_accuracy()/get_accuracy()` gated to MIP 1.
  - Origin: deprecated boolean setter plus newer `set_origin_unknown()`, `set_origin_unix_epoch()`, `set_origin()`, and query helpers.
  - Identity: namespace/name/uid for MIP 1, name/UUID for MIP 0.
  - Description and user attributes.
- MIP-sensitive behavior is pervasive. Many APIs are guarded by documented preconditions like `@bt_pre_clock_cls_with_mip{..., 1}`.
- `bt_clock_class_set_origin_status`, `*_set_namespace_status`, `*_set_name_status`, etc. report allocation failure for copied strings.
- Utility API: `bt_clock_class_cycles_to_ns_from_origin()` with overflow-aware status enum.
- Reference helpers/macros mirror the rest of the API: `get_ref()/put_ref()`, `BT_CLOCK_CLASS_*`.

Dependencies:
- Depends on `types.h` for `bt_self_component`, `bt_value`, `bt_uuid`, `bt_property_availability`, status-code macros, and MIP-related annotations/macros.

Integration role:
- A stream class can define a default clock class; messages then carry `bt_clock_snapshot` values tied back to this metadata.
- Conversion utility centralizes the math used to interpret raw clock cycles as nanoseconds from origin.

Risks:
- Many invariants are semantic, not type-enforced: frequency must be nonzero and not `UINT64_C(-1)`, offset cycles must be less than frequency, MIP-specific calls must match the creating graph’s effective MIP.
- API is in migration: deprecated origin and precision accessors coexist with MIP 1 replacements.
- Identity/origin concepts are subtle: correlation can come from Unix epoch or custom origin even when identity differs.
- Several returned strings/UID pointers are only stable until the clock class is modified.
- There is at least one visible doc/code mismatch risk: `@bt_pre_not_null{namespace}` in `bt_clock_class_set_namespace()` while the parameter name is `ns`.

Study notes:
- The split between “origin” and “identity” is central: origin determines time correlation; identity distinguishes equivalent clock domains.
- The separate offset-seconds/offset-cycles design exists to avoid overflow with high-frequency clocks.
- MIP version is a major compatibility axis; study every MIP-conditioned property together.
