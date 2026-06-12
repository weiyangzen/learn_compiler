# Chunk Research: chunk_53da7ce94953_0001

Source path: `sources/linux/net/bluetooth/mgmt.c`
Line range: 1-10238

## Scope

This chunk covers the beginning and majority of the Linux Bluetooth management socket implementation. It defines the management protocol version/revision, advertised command/event opcode tables, HCI-to-management status conversion, most management command handlers, the handler dispatch table, and many exported event helpers used by HCI, SMP, advertising, discovery, and power-management code. The range ends inside `is_filter_match()`, after UUID-based EIR filtering but before the duplicate-filter restart logic and the remaining device-found/discovery/channel registration tail.

## APIs And Entry Points

- Public constants and command/event tables: `MGMT_VERSION`, `MGMT_REVISION`, `mgmt_commands`, `mgmt_events`, plus reduced untrusted command/event tables.
- Public helpers exported from this chunk include `mgmt_fill_version_info()`, `mgmt_get_adv_discov_flags()`, `mgmt_get_connectable()`, `mgmt_new_settings()`, `mgmt_phy_configuration_changed()`, index/power callbacks, key-notification callbacks, connection/pairing event callbacks, and local-name/class completion callbacks.
- The central dispatch object is `static const struct hci_mgmt_handler mgmt_handlers[]`, mapping management opcodes to handlers, expected sizes, and flags such as `HCI_MGMT_NO_HDEV`, `HCI_MGMT_UNTRUSTED`, `HCI_MGMT_VAR_LEN`, `HCI_MGMT_UNCONFIGURED`, and `HCI_MGMT_HDEV_OPTIONAL`.
- Read/query handlers include version, commands, regular/unconfigured/extended index lists, controller info, extended info, configuration info, PHY configuration, controller capabilities, experimental features, device flags, advertising features/size, advertising monitor features, local OOB data, connection info, clock info, mesh features, connections, and default system/runtime config handlers delegated to `mgmt_config.h`.
- Configuration command handlers include powered, discoverable, connectable, fast connectable, bondable, link security, SSP, LE, BR/EDR, local name, device class, appearance, static/public address, external config, scan params, secure connections, debug keys, privacy, wideband speech, blocked keys, default PHY, default config, device flags, mesh receiver, and raw synchronous HCI command passthrough.
- Device/security lifecycle handlers include link key/LTK/IRK loading, remote OOB add/remove, pairing/cancel/unpair, disconnect, PIN/user-confirm/passkey replies, block/unblock, add/remove device, and LE connection parameter loading.
- Advertising and monitoring handlers include legacy `set_advertising`, multi-instance add/remove, extended advertising params/data split flow, advertising size/features queries, advertising monitor add/remove with optional RSSI thresholds, and mesh advertising send/cancel.

## Control Flow

Management commands follow a repeated pattern: validate payload length or enum values, check controller capabilities and flags, lock `hdev` where shared state is touched, reject conflicting pending commands, mutate `hdev` state or lists, and respond synchronously or queue asynchronous HCI work.

Asynchronous command execution uses `mgmt_pending_add()` or `mgmt_pending_new()` to retain the socket, opcode, parameter buffer, and optional callback/user data. HCI work is usually submitted with `hci_cmd_sync_queue()` when the controller must be running, or `hci_cmd_sync_submit()` for operations allowed during setup/power transitions. Completion callbacks validate the pending command with `mgmt_pending_valid()` or `mgmt_pending_listed()`, send `mgmt_cmd_complete()` or `mgmt_cmd_status()`, emit follow-up events such as `MGMT_EV_NEW_SETTINGS`, then free/remove the pending command.

Power and settings control is split across direct handlers and controller lifecycle callbacks. `set_powered()` queues `set_powered_sync()`, while `mgmt_power_on()`, `__mgmt_power_off()`, and `mgmt_set_powered_failed()` reconcile pending commands, restart LE background actions, send settings events, and complete or fail outstanding operations. Related setters often support a powered-off fast path that only flips host-side flags and emits settings without HCI traffic.

Discovery flow uses `start_discovery_internal()` and `start_service_discovery()` to validate discovery type, clear prior filters, populate `hdev->discovery` fields, enqueue `hci_start_discovery_sync()`, and transition through `DISCOVERY_STARTING` to `DISCOVERY_FINDING`. `stop_discovery()` verifies the active type, queues `hci_stop_discovery_sync()`, and moves through `DISCOVERY_STOPPING` to `DISCOVERY_STOPPED`. The chunk begins the result-filtering side with `eir_has_uuids()` and `is_filter_match()`.

Advertising flow distinguishes the global Set Advertising mode from instance-based advertising. Set Advertising toggles flags and possibly starts/stops instance 0. Add Advertising creates or updates `adv_info`, validates managed TLV data, emits added events for new instances, and schedules the chosen instance when powered. Extended advertising separates parameter registration from data upload, removing pending/new instances on failure.

Pairing flow attaches management pending commands to `hci_conn` callbacks. `pair_device()` creates or reuses BR/EDR or LE connections, records `cmd->user_data = hci_conn_get(conn)`, installs connect/security/disconnect confirmation callbacks, and completes through `pairing_complete()` or SMP completion. User pairing responses route either to SMP helpers for LE or HCI commands for BR/EDR.

## State And Data Effects

- `hdev` flags are the main state surface: power, connectable, discoverable, bondable, BR/EDR, LE, SSP, secure connections, debug keys, privacy, advertising, fast connectable, wideband speech, mesh, experimental feature flags, RPA state, and configuration/unconfigured state.
- `hdev->mgmt_pending` tracks in-flight commands and is guarded by `hdev->mgmt_pending_lock` for sync-worker checks. Many user-visible busy responses are based on pending operations that would race over the same HCI state.
- Timed work is initialized in `mgmt_init_hdev()` for discoverable timeout, service-cache refresh, RPA expiry, and mesh send completion. Index removal cancels these delayed works.
- Persistent or semi-persistent controller data is updated in lists and caches: UUID list, link keys, LTKs, IRKs, blocked keys, accept/reject lists, LE connection parameters, remote OOB data, advertising instances, advertising monitors, and mesh transmit handles.
- Discovery state includes type, RSSI threshold, UUID filters, limited mode, result filtering, invalid RSSI reporting, paused state, and discovery state machine values.
- Socket subscription behavior changes after some reads: extended index reads switch sockets to extended index events; extended info reads switch from local-name/class events to extended-info events; OOB and experimental-feature reads enable their corresponding event classes.
- Event emission uses `mgmt_send_event()`/`mgmt_send_event_skb()` wrappers with trusted-only or limited socket flags and optional skip sockets so command initiators do not receive duplicate notifications.

## Dependencies

- Public Bluetooth management ABI definitions come from `<net/bluetooth/mgmt.h>`, with HCI device/connection primitives from `<net/bluetooth/hci_core.h>`, socket helpers from `<net/bluetooth/hci_sock.h>`, and L2CAP/SMP integration from `<net/bluetooth/l2cap.h>` and `"smp.h"`.
- Management utility/config helpers come from `"mgmt_util.h"` and `"mgmt_config.h"`, including pending-command helpers, command/event sending, and default system/runtime config handlers.
- Advertising data parsing/building depends on `"eir.h"` helpers for EIR/TLV append and name length calculations.
- Vendor/extension paths depend on `"msft.h"` and `"aosp.h"` for advertising monitor support, quality reports, and controller capability reporting.
- Most hardware effects are delegated to HCI core sync helpers: `hci_set_powered_sync`, scan/connectable/discoverable updates, LE host support writes, advertising setup/update/scheduling/removal, clock/connection-info reads, local OOB reads, passive scan updates, link aborts, and connection parameter updates.
- SMP functions handle LE OOB generation, pairing cancellation/removal, user confirmation replies, and key storage interactions.

## Risks And Invariants

- Locking discipline is critical. Most `hdev` mutable state is read or written under `hci_dev_lock(hdev)`, while sync workers separately verify pending commands under `hdev->mgmt_pending_lock`. The visible comment in `set_device_flags()` notes a possible early-lock concern around `hdev->conn_flags`.
- Pending-command lifetime is delicate because async completions may race with cancellation, power-off, or index removal. Completion functions usually guard with `-ECANCELED`, `mgmt_pending_valid()`, or `mgmt_pending_listed()` before dereferencing command state.
- Variable-length command parsing must preserve overflow guards. Several handlers compute maximum counts from `U16_MAX`, compare expected lengths with `struct_size()`, and reject mismatches before walking arrays.
- State is sometimes intentionally changed before HCI completion so later data generation observes the requested target state. Error paths must restore flags where needed, such as SSP, BR/EDR, advertising instances, or secure connection state.
- Powered-off behavior is not uniform: some commands are rejected, some only change stored host policy, and some are allowed during configuration. Changing this matrix can break userspace expectations.
- Address-type conversion is central. Management address types are converted to HCI LE address types by `le_addr_type()` and back by `link_to_bdaddr()`; wrong conversions affect pairing, key storage, connection lookup, and event identity.
- Advertising TLV validation rejects user-provided fields that are managed by flags. This protects EIR uniqueness and reserved space calculations; weakening it can produce malformed advertising data.
- Key-loading paths intentionally skip blocked or invalid keys rather than failing the whole command in some cases. This behavior is part of persistence compatibility.
- Experimental feature setters mix global no-controller features and per-controller features; index validation must stay aligned with each feature UUID.

## Unresolved Cross-Chunk References

- The chunk ends inside `is_filter_match()`. The remaining RSSI duplicate-filter restart logic, advertising-monitor device-found/lost handling, mesh/device-found reporting, remote-name/discovering/suspend/resume events, channel registration, init/exit, and cleanup functions are outside this line range.
- `mgmt_send_event()`, `mgmt_send_event_skb()`, `mgmt_cmd_complete()`, pending-command list helpers, and management-channel dispatch internals are declared elsewhere and are only consumed here.
- Several handlers referenced in `mgmt_handlers[]` come from `mgmt_config.h` rather than this source chunk: default system/runtime config read/write operations.
- The exact HCI sync helper semantics, workqueue ordering, and flag definitions live in HCI core files and headers outside this chunk.
- SMP pairing and key-store semantics are delegated to SMP code outside this range; this chunk only shows the management-facing callbacks and command routing.
- Advertising monitor backends depend on Microsoft extension support and HCI monitor helpers outside this file.
