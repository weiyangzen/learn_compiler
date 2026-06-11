# Research: sources/bpf-next/drivers/block/drbd/drbd_state_change.h

Source group: `group-001064-c1d30cd41786`
Grouped report: `Docs/researches/groups/group-001064-c1d30cd41786_research.md`

## `sources/bpf-next/drivers/block/drbd/drbd_state_change.h`
- Purpose: defines the snapshot structures used to capture old/new state across resource, connection, device, and peer-device scopes for notifications and post-change processing.
- Important symbols:
  - `struct drbd_resource_state_change`
  - `struct drbd_device_state_change`
  - `struct drbd_connection_state_change`
  - `struct drbd_peer_device_state_change`
  - `struct drbd_state_change` aggregate with inline `resource[1]` plus pointer-based arrays for the rest.
- Dependencies/configuration: depends on DRBD enum types and kernel `list_head`; notification prototypes depend on `struct sk_buff` and `enum drbd_notification_type`.
- Integration role: allocated in `drbd_state.c` before mutation, filled with `[OLD]` and `[NEW]` values, then consumed by `broadcast_state_change()` and netlink-style notifier helpers.
- Risks:
  - `peer_devices` is stored as a flattened `n_devices * n_connections` array; readers must preserve the original enumeration order.
  - Lifetime is manual: `remember_old_state()` increments krefs, `forget_state_change()` must release them.
- Study notes: the structures are optimized for batched notification emission, not for random access. The `[2]` arrays encode old/new without separate object copies.
