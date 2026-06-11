# Research: sources/bpf-next/net/nfc/hci/core.c

Source group: `group-004119-c226849b3474`
Grouped report: `Docs/researches/groups/group-004119-c226849b3474_research.md`

## `sources/bpf-next/net/nfc/hci/core.c`
- Purpose: central HCI device runtime for message TX/RX workqueues, command completion, target discovery, NFC core op registration, and lifecycle management.
- Important symbols: `nfc_hci_result_to_errno`; pipe reset helpers; `nfc_hci_msg_tx_work` and `nfc_hci_msg_rx_work`; `__nfc_hci_cmd_completion`; inbound handlers `nfc_hci_resp_received`, `nfc_hci_cmd_received`, `nfc_hci_event_received`; discovery helpers `nfc_hci_sak_to_protocol`, `nfc_hci_target_discovered`; `hci_nfc_ops`; allocation/register/free entry points.
- Dependencies: depends on LLC transport abstraction (`nfc_llc_*`), HCP helpers (`nfc_hci_hcp_message_rx/tx`), driver hooks in `hdev->ops`, Linux workqueues/timers/SKB queues, and NFC core APIs such as `nfc_targets_found()`.
- Integration role: bridges low-level HCP messaging to the generic `struct nfc_ops` surface, manages outstanding command serialization, and translates HCI notifications/events into NFC target discovery and upper-layer callbacks.
- Risks: only one pending command is supported via `cmd_pending_msg`; message TX work drops timed-out commands opportunistically when the timer is no longer pending; inbound command processing mutates pipe maps from controller notifications and then always emits an HCI response; target parsing is strict on lengths and may escalate protocol issues to `nfc_hci_driver_failure()`.
- Study notes: `hci_dev_session_init()` is the bring-up path worth tracing first; it connects admin gate, checks/restores session identity, and seeds the gate/pipe table before the NFC device is exposed.
