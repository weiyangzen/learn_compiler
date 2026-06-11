# Research: sources/babeltrace/src/common/object-struct.h

Source group: `group-000011-149f36b0923d`
Grouped report: `Docs/researches/groups/group-000011-149f36b0923d_research.md`

## `sources/babeltrace/src/common/object-struct.h`
- Purpose: defines the base object layout for Babeltrace internal/publicly exposed objects.
- Important symbols/configuration: `struct bt_object` holds `is_shared`, `ref_count`, `release_func`, `spec_release_func`, `parent_is_owner_listener_func`, and optional `parent`.
- Dependencies/integration: consumed by `common/object.h`; the “first member” requirement makes this an ABI/layout contract for derived objects.
- Risks/study notes: because inheritance is by C struct prefixing, any deviation from first-member placement breaks casts and refcount helpers.
