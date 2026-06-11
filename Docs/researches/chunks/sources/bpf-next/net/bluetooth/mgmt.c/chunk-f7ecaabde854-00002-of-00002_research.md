## `sources/bpf-next/net/bluetooth/mgmt.c`

Partial chunk covering Bluetooth management event emission for discovery, advertisement monitoring, mesh discovery, suspend/resume notifications, channel registration, and socket cleanup.

**Purpose:**  
This code translates lower-level HCI discovery/advertising state into Bluetooth management API events such as `MGMT_EV_DEVICE_FOUND`, `MGMT_EV_ADV_MONITOR_DEVICE_FOUND`, `MGMT_EV_MESH_DEVICE_FOUND`, `MGMT_EV_DISCOVERING`, controller suspend/resume events, and advertisement monitor lost/found notifications.

**Important symbols and behavior:**

- `mgmt_adv_monitor_device_lost()` emits `MGMT_EV_ADV_MONITOR_DEVICE_LOST` with monitor handle and peer address.
- `mgmt_send_adv_monitor_device_found()` wraps an existing `MGMT_EV_DEVICE_FOUND` skb into an `MGMT_EV_ADV_MONITOR_DEVICE_FOUND` event by prepending a monitor handle.
- `mgmt_adv_monitor_device_found()` coordinates whether a discovery report is sent as a normal device-found event, advertisement-monitor-found event, both, or freed.
- `mesh_device_found()` emits `MGMT_EV_MESH_DEVICE_FOUND` for LE mesh discovery, optionally filtering by requested advertising data types in `hdev->mesh_ad_types`.
- `mgmt_device_found()` is the main visible discovery reporting path. It applies active/passive discovery rules, service/result filtering, limited-discovery filtering, RSSI compatibility handling, optional Class of Device EIR insertion, and then delegates advertisement-monitor handling.
- `mgmt_remote_name()` emits a device-found event containing complete name EIR data, or sets `MGMT_DEV_FOUND_NAME_REQUEST_FAILED` if no name is available.
- `mgmt_discovering()`, `mgmt_suspending()`, and `mgmt_resuming()` emit controller state events.
- `chan` binds management handlers to `HCI_CHANNEL_CONTROL`.
- `mgmt_init()` / `mgmt_exit()` register and unregister the management channel.
- `mgmt_cleanup()` drains pending mesh transmissions associated with a socket across all HCI devices.

**Dependencies and integration points:**

- Relies heavily on Bluetooth core structures and helpers: `struct hci_dev`, `bdaddr_t`, `struct sk_buff`, `mgmt_alloc_skb()`, `mgmt_event()`, `mgmt_event_skb()`, `hci_discovery_active()`, `hci_is_adv_monitoring()`, and HCI device flags/quirks.
- Uses kernel list traversal over `hdev->monitored_devices`, `hdev->pend_le_reports`, and global `hci_dev_list`.
- Uses EIR parsing/building helpers: `eir_has_uuids()`, `eir_get_data()`, `eir_append_data()`, `eir_precalc_len()`, `eir_skb_put_data()`.
- Integrates with advertisement monitor offload support through `msft_monitor_supported(hdev)`.
- Uses little-endian conversion helpers for ABI-facing event fields: `cpu_to_le16`, `cpu_to_le32`, `cpu_to_le64`.

**Risks and correctness notes:**

- Event ABI layout is sensitive: skb allocation sizes must exactly match the event header plus appended EIR/scan-response payloads.
- `mgmt_send_adv_monitor_device_found()` assumes the input skb payload is already formatted as `struct mgmt_ev_device_found`.
- Mesh AD type scanning advances by `eir[i] + 1`; malformed advertising data with inconsistent lengths could be relevant to bounds-safety review, though this chunk only shows the loop condition.
- `mgmt_device_found()` mutates local `eir_len` after appending Class of Device data; correctness depends on allocation including the extra 5 bytes.
- Ownership of `skb` is transferred conditionally in `mgmt_adv_monitor_device_found()`: it sends via `mgmt_event_skb()` or frees with `kfree_skb()`.
- `hdev->advmon_pend_notify` and `dev->notified` coordinate duplicate notification behavior; subtle ordering bugs here could affect whether monitor events are suppressed or duplicated.

**Study notes:**

- This chunk is centered on the management API boundary: internal discovery state becomes user-visible mgmt events.
- Normal discovery, passive LE reporting, mesh discovery, and advertisement monitoring share the same underlying advertisement reports but have different delivery rules.
- Backward compatibility is explicit: invalid RSSI may be reported as `0` for BR/EDR device discovery unless service discovery behavior requests invalid RSSI reporting.
- Advertisement-monitor events reuse the standard device-found event shape, with a monitor handle prepended for monitor-specific reporting.
- Channel registration at the end shows this file participates directly in exposing the Bluetooth control management interface through `HCI_CHANNEL_CONTROL`.
