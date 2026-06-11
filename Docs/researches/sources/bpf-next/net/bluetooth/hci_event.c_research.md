# Research: sources/bpf-next/net/bluetooth/hci_event.c

Source group: `group-004032-99d6143a0279`
Grouped report: `Docs/researches/groups/group-004032-99d6143a0279_research.md`

## `sources/bpf-next/net/bluetooth/hci_event.c`
Purpose: central HCI event dispatcher for the kernel Bluetooth stack. It parses controller event packets, command-complete/status responses, LE meta-events, and updates `hci_dev`/`hci_conn` state, security state, discovery state, advertising state, and management notifications.

Important symbols/configuration:
- `hci_event_packet()` is the top-level entry point; it clones the received event for later retrieval, strips the HCI header, dispatches via `hci_event_func()`, then completes any pending request callback.
- Parsing helpers `hci_ev_skb_pull()`, `hci_cc_skb_pull()`, `hci_le_ev_skb_pull()` wrap `skb_pull_data()` and log malformed payloads.
- Table-driven dispatch is the core design:
  - `hci_cc_table[]`: command-complete handlers by opcode.
  - `hci_cs_table[]`: command-status handlers by opcode.
  - `hci_le_ev_table[]`: LE subevent handlers by subevent id.
  - `hci_ev_table[]`: normal event handlers by event id.
- `handle_cmd_cnt_and_timer()` maintains command-credit and timeout bookkeeping for the host/controller command pipeline.
- Connection/discovery hot paths:
  - BR/EDR: `hci_conn_complete_evt()`, `hci_disconn_complete_evt()`, `hci_remote_features_evt()`, `hci_remote_name_evt()`.
  - LE: `le_conn_complete_evt()`, `process_adv_report()`, `hci_le_adv_report_evt()`, `hci_le_ext_adv_report_evt()`.
- Security/pairing hot paths:
  - `hci_auth_complete_evt()`, `hci_encrypt_change_evt()`, `hci_link_key_request_evt()`, `hci_link_key_notify_evt()`, `hci_le_ltk_request_evt()`, SSP/OOB handlers.
- Power-management bookkeeping: `hci_store_wake_reason()` records the first wake reason while suspended.

Dependencies/integration:
- Depends heavily on `hci_core.h` types and helpers (`hci_conn_hash_lookup_*`, `hci_send_cmd`, flag helpers, queue/work APIs).
- Management-plane integration is pervasive through `mgmt_*` callbacks in `mgmt.h`.
- Security/privacy logic uses `smp.h`, IRK/LTK lookup, `crypto_memneq`, and address-resolution helpers.
- Extended/vendor behavior hooks include `msft_vendor_evt`, EIR parsing (`eir.h`), debugfs/sysfs connection setup, and ISO/CIS/BIG handling.

Integration role:
- This file is effectively the state machine bridge between raw controller events and higher Bluetooth subsystems.
- It normalizes controller responses into kernel state transitions, triggers mgmt/user-visible notifications, and schedules follow-up commands or work items.
- It also enforces several protocol/security invariants before upper layers see a connection as established.

Risks:
- Extremely stateful and lock-heavy: many handlers assume `hdev->lock`, manipulate delayed work, and coordinate with pending command state.
- Parser safety is guarded, but many events are variable-length; malformed length handling is critical and spread across handlers.
- Duplicate event handling is security/stability sensitive; explicit guards against repeated connection-complete processing prevent handle reuse/corruption.
- Security-sensitive checks are easy to regress: zero link key rejection, same-BDADDR connection rejection, encryption key-size downgrade handling, privacy/RPA handling, auth-failure disconnects.
- Several handlers rely on `hci_sent_cmd_data()` matching the most recent command payload; incorrect sequencing would corrupt state updates.

Study notes:
- Read this as four layers: packet parsing helpers, opcode/event dispatch tables, per-event state handlers, then `hci_event_packet()` orchestration.
- Track a few key flags to understand behavior: `HCI_INQUIRY`, `HCI_LE_SCAN`, `HCI_LE_ADV`, `HCI_CONN_AUTH_PEND`, `HCI_CONN_ENCRYPT_PEND`, `HCI_RPA_EXPIRED`.
- For LE discovery, `process_adv_report()` is the main policy engine: address resolution, auto-connect triggering, pending ADV/SCAN_RSP merge, and mgmt reporting.
- For connection setup, compare BR/EDR (`hci_conn_complete_evt`) with LE (`le_conn_complete_evt`) and ISO (`hci_le_cis_established_evt`, BIG handlers); the same lifecycle pattern repeats with different transport-specific state.
