# Research: sources/bpf-next/net/bluetooth/mgmt.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/net/bluetooth/mgmt.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/net/bluetooth/mgmt.c/chunk-f7ecaabde854-00001-of-00002_research.md` |
| 2 | 262144-272615 | `Docs/researches/chunks/sources/bpf-next/net/bluetooth/mgmt.c/chunk-f7ecaabde854-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-f7ecaabde854-00001-of-00002`

## `sources/bpf-next/net/bluetooth/mgmt.c`

Partial view of the Linux Bluetooth HCI Management interface implementation. This chunk defines much of the mgmt socket command surface, mapping userspace management opcodes to HCI controller actions, kernel `hci_dev` state, pending command tracking, and mgmt events.

**Purpose and integration role:**  
The file is the central dispatcher and implementation layer for BlueZ/kernel management commands on `HCI_CHANNEL_CONTROL`. It exposes controller inventory, settings, pairing, discovery, advertising, OOB data, experimental features, mesh, device lists, connection info, and advertising monitor operations. The visible `mgmt_handlers[]` table binds `MGMT_OP_*` command indexes to handler functions, required payload sizes, and flags such as `HCI_MGMT_VAR_LEN`, `HCI_MGMT_UNTRUSTED`, `HCI_MGMT_NO_HDEV`, `HCI_MGMT_UNCONFIGURED`, and `HCI_MGMT_HDEV_OPTIONAL`.

**Important symbols and configuration:**
- `MGMT_VERSION` is `1`; `MGMT_REVISION` is `23`.
- `mgmt_commands[]`, `mgmt_events[]` advertise supported trusted command/event ABI.
- `mgmt_untrusted_commands[]`, `mgmt_untrusted_events[]` restrict non-trusted sockets mostly to read-only controller/index/config queries.
- `mgmt_status_table[]`, `mgmt_errno_status()`, and `mgmt_status()` translate HCI status or Linux errno values into `MGMT_STATUS_*`.
- Event wrappers `mgmt_index_event()`, `mgmt_limited_event()`, `mgmt_event()`, and `mgmt_event_skb()` standardize mgmt event emission on `HCI_CHANNEL_CONTROL`.
- Controller capability helpers include `get_supported_settings()`, `get_current_settings()`, `get_supported_phys()`, `get_selected_phys()`, `get_configurable_phys()`, `get_supported_adv_flags()`.
- `mgmt_init_hdev()` initializes delayed work items for discovery timeout, service cache, RPA expiry, and mesh send completion, and marks devices as mgmt-controlled.
- Conditional feature handling appears under `CONFIG_BT_FEATURE_DEBUG` and `CONFIG_BT_LE`.

**Major visible command areas:**
- Controller/index queries: `read_version`, `read_commands`, `read_index_list`, `read_unconf_index_list`, `read_ext_index_list`, `read_controller_info`, `read_ext_controller_info`, `read_config_info`, `read_controller_cap`.
- Power/settings: `set_powered`, `set_discoverable`, `set_connectable`, `set_bondable`, `set_link_security`, `set_ssp`, `set_le`, `set_bredr`, `set_secure_conn`, `set_debug_keys`, `set_privacy`, `set_static_address`, `set_scan_params`, `set_wideband_speech`.
- Pairing/security material: `load_link_keys`, `load_long_term_keys`, `load_irks`, `set_blocked_keys`, pairing replies, OOB add/remove/read paths, `pair_device`, `cancel_pair_device`, `unpair_device`.
- Discovery: `start_discovery`, `start_limited_discovery`, `start_service_discovery`, `stop_discovery`, `confirm_name`.
- Advertising: legacy `set_advertising`, multi-instance `add_advertising`/`remove_advertising`, extended advertising split into `add_ext_adv_params` and `add_ext_adv_data`, plus size/feature queries.
- Device lists and flags: `add_device`, `remove_device`, `get_device_flags`, `set_device_flags`, accept/reject list handling, LE connection parameter loading.
- Experimental features: UUID-backed features for debug, quality report, offload codecs, LE simultaneous roles, ISO socket, and mgmt mesh.
- Mesh: `set_mesh`, `mesh_features`, `mesh_send`, `mesh_send_cancel`, with send handles and delayed completion.
- Advertising monitor support: read features, add pattern monitors, add pattern monitors with RSSI, remove monitors.
- Direct HCI bridge: `mgmt_hci_cmd_sync` validates variable request length and runs a synchronous HCI command through mgmt.

**Dependencies:**  
This code depends heavily on kernel Bluetooth core APIs from `hci_core.h`, `hci_sock.h`, `l2cap.h`, and mgmt ABI definitions from `mgmt.h`. Internal dependencies include `smp.h` for LE pairing/security, `mgmt_util.h` for pending command and event helpers, `mgmt_config.h` for default config handlers referenced in `mgmt_handlers[]`, `msft.h` for Microsoft extension capability paths, `eir.h` for EIR/TLV construction, and `aosp.h` for quality report support.

**Concurrency and lifecycle notes:**  
Most state mutation is guarded with `hci_dev_lock(hdev)`. Pending async operations use `mgmt_pending_add/new`, `mgmt_pending_valid/listed`, `mgmt_pending_free/remove`, and `hci_cmd_sync_queue/submit`. Several sync callbacks copy command params while holding `mgmt_pending_lock` to avoid use-after-free after cancellation. Index removal and power-off paths flush pending commands and delayed work, returning `INVALID_INDEX` or `NOT_POWERED` depending on lifecycle state.

**ABI and validation details:**  
Variable-length commands repeatedly compute maximum counts from `U16_MAX`, then validate `struct_size(...) == len`; examples include link keys, LTKs, IRKs, connection params, advertising monitor patterns, service discovery UUIDs, and HCI command sync params. Multi-byte fields are converted with `cpu_to_le*`, `le*_to_cpu`, and unaligned helpers. Advertising TLV validation rejects caller-supplied fields that are managed by mgmt flags, such as flags, TX power, local name, and appearance.

**Risks and review points:**
- `set_device_flags()` reads `hdev->conn_flags` before taking `hci_dev_lock()`, and the source comment explicitly questions this.
- `tlv_data_is_valid()` reads `data[i + 1]` before the final `i + cur_len >= len` bounds check for nonzero `cur_len`; worth studying carefully in the full context.
- Several handlers mutate software state before queuing HCI operations, then rely on completion/error paths to restore or finalize state.
- The mesh and advertising paths coordinate software rotation, HCI advertising instances, pending flags, and delayed work; these are high-risk for stale instance or cancellation bugs.
- The chunk ends mid-function in `is_filter_match()`, so discovery result filtering behavior is incomplete here and should not be inferred beyond the visible RSSI/UUID helper setup.

**Study notes:**  
Start from `mgmt_handlers[]` to map opcodes to implementation. Then follow each command’s pattern: validate ABI length and params, check capability/power/pending state, mutate `hci_dev`, queue HCI sync work if needed, and emit `mgmt_cmd_complete/status` plus any events. For protocol correctness, pay special attention to address type conversion via `le_addr_type()` and `link_to_bdaddr()`, endianness on mgmt structs, and which operations are permitted while powered off versus requiring an active controller.

### Chunk 2: `chunk-f7ecaabde854-00002-of-00002`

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
