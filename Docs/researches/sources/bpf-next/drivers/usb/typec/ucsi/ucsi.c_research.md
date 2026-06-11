# Research: sources/bpf-next/drivers/usb/typec/ucsi/ucsi.c

Source group: `group-003465-ffb0b8871b85`
Grouped report: `Docs/researches/groups/group-003465-ffb0b8871b85_research.md`

## `sources/bpf-next/drivers/usb/typec/ucsi/ucsi.c`
- **Purpose:** UCSI core implementation: command/ACK sequencing, connector lifecycle, partner/cable/altmode registration, role swaps, PDO/identity retrieval, notification enablement, and async work orchestration.
- **Important symbols:** `ucsi_notify_common()`, `ucsi_sync_control_common()`, `ucsi_send_command()`, `ucsi_connector_change()`, `ucsi_register_port()`, `ucsi_init()`, `ucsi_resume()`, `ucsi_con_mutex_lock()`, and the `ucsi_ops` typec role-swap callbacks. `struct ucsi_work` plus `ucsi_partner_task()` implement deferred partner follow-up polling.
- **Dependencies:** Core Type-C/USB role APIs, altmode helpers from `displayport.c`/`thunderbolt.c`, power-supply helpers from `psy.c`, PD identity/capabilities APIs, tracepoints, and transport hooks provided through `struct ucsi_operations`.
- **Integration role:** This is the subsystem bridge between abstract UCSI transport implementations and the Linux Type-C object model. Backend drivers only need to implement register/message I/O and optional quirks; this file does almost all protocol and object-state work.
- **Risks:** The core is heavily asynchronous. State transitions depend on ordered workqueue callbacks, completion signaling, and cached connector bitmaps. `ucsi_con_mutex_lock()` busy-waits with `msleep(20)` until disconnect or lock acquisition, which is simple but latency-prone. Cleanup logic in `ucsi_unregister()` is careful but complex because queued partner tasks self-free.
- **Study notes:** Best reading order is `ucsi_create/register` -> `ucsi_init` -> `ucsi_register_port` -> `ucsi_handle_connector_change`. The altmode path is split between discovery/registration here and protocol-specific behavior in `displayport.c` and `thunderbolt.c`. Quirk handling worth noting: `UCSI_NO_PARTNER_PDOS`, `UCSI_DELAY_DEVICE_PDOS`, and `UCSI_USB4_IMPLIES_USB`.
