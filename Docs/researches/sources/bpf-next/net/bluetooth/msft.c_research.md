# Research: sources/bpf-next/net/bluetooth/msft.c

Source group: `group-004036-4877eefddf33`
Grouped report: `Docs/researches/groups/group-004036-4877eefddf33_research.md`

## `sources/bpf-next/net/bluetooth/msft.c`
Purpose: implements Microsoft vendor-extension support, primarily LE advertisement monitor offload, handle mapping, vendor event parsing, and suspend/resume restoration.

Important symbols/configuration:
- Vendor opcodes and packet layouts: `MSFT_OP_READ_SUPPORTED_FEATURES`, `MSFT_OP_LE_MONITOR_ADVERTISEMENT`, cancel/filter-enable ops, and `MSFT_EV_LE_MONITOR_DEVICE`.
- Runtime state:
  - `struct msft_data`: feature bitmap, vendor event prefix, monitor handle maps, address-filter list, state flags, `filter_lock`.
  - `struct msft_monitor_advertisement_handle_data`: maps controller handle to mgmt handle plus RSSI/filter parameters.
  - `struct msft_monitor_addr_filter_data`: tracks per-device address filters and add/remove state.
- Lifecycle/API:
  - `msft_register/release`, `msft_do_open/do_close`, `msft_suspend_sync/resume_sync`.
  - `msft_add_monitor_pattern`, `msft_remove_monitor`, `msft_set_filter_enable`, `msft_vendor_evt`, `msft_get_features`, `msft_curve_validity`.

Dependencies/integration:
- Uses synchronous HCI vendor commands via `__hci_cmd_sync()` / `__hci_cmd_sync_status()`.
- Integrates with generic adv monitor infrastructure (`struct adv_monitor`, `hdev->adv_monitors_idr`, monitored device notifications).
- Uses mgmt notification helpers such as `mgmt_adv_monitor_device_lost()` indirectly through monitored-device handling.

Risks:
- Locking is nontrivial: some helpers require `hdev->lock`, others `hci_req_sync_lock`, others `msft->filter_lock`; mistakes here would cause races/UAFs.
- `msft_set_filter_enable()` ignores the return code and always returns `0` after invoking the callback, so callers cannot detect transport failure from the function result.
- Address-filter state transitions (`ADDING`, `REMOVING`, etc.) are race-avoidance mechanisms; maintenance changes must preserve them carefully.
- `read_supported_features()` trusts vendor reply structure sizes after only a minimum-length check; prefix data validity depends on controller correctness.

Study notes:
- There are two monitor layers: pattern monitors exposed to mgmt and extra address-filter monitors used internally for per-device tracking when the quirk is enabled.
- Suspend/resume logic intentionally removes offloaded monitors on suspend and reconstructs them on resume/open because controller state is not persistent.
