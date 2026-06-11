# Research: sources/bpf-next/net/nfc/nci/hci.c

Source group: `group-004119-c226849b3474`
Grouped report: `Docs/researches/groups/group-004119-c226849b3474_research.md`

## `sources/bpf-next/net/nfc/nci/hci.c`
- Purpose: HCI-over-NCI compatibility layer implementing ETSI HCP semantics on top of NCI data connections.
- Important symbols: NCI-side HCP structs/macros; `nci_hci_send_data`; public HCI-like APIs `nci_hci_send_event/cmd`, `nci_hci_get_param/set_param`, `nci_hci_connect_gate`, `nci_hci_clear_all_pipes`, `nci_hci_dev_session_init`; inbound handling `nci_hci_data_received_cb`, `nci_hci_hcp_message_rx`, command/event/response processors.
- Dependencies: uses NCI request/data APIs, `nci_conn_info`, HCI init data inside `ndev->hci_dev`, and driver HCI callbacks (`hci_event_received`, `hci_cmd_received`, `hci_load_session`).
- Integration role: provides an HCI management plane for NCI controllers/NFCEEs that expose an HCI network, allowing the NCI stack to reuse HCI-style gate/pipe session logic.
- Risks: the synchronous command path reuses the global NCI request/completion machinery, so HCI command traffic is serialized with core NCI control requests; RX fragment reassembly mirrors HCI core behavior and has similar single-stream assumptions; some command completion paths call `nci_req_complete()` both in specific handlers and again after dispatch, which is safe only because completion ignores non-pending requests.
- Study notes: `nci_hci_dev_session_init()` parallels `net/nfc/hci/core.c` session initialization closely; comparing the two shows how HCI is tunneled over NCI data connections.
