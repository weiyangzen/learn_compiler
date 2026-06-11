# Research: sources/bpf-next/net/nfc/hci/command.c

Source group: `group-004119-c226849b3474`
Grouped report: `Docs/researches/groups/group-004119-c226849b3474_research.md`

## `sources/bpf-next/net/nfc/hci/command.c`
- Purpose: synchronous/asynchronous HCI command/event helpers plus gate/pipe lifecycle management for the kernel NFC HCI stack.
- Important symbols: `MAX_FWI` as the hardcoded command completion window; `nfc_hci_execute_cmd[_async]`; `nfc_hci_send_event/cmd/cmd_async`; parameter wrappers `nfc_hci_set_param` and `nfc_hci_get_param`; pipe operations `open/close/create/delete/clear`; public gate APIs `nfc_hci_connect_gate` and `nfc_hci_disconnect_*`.
- Dependencies: relies on `nfc_hci_hcp_message_tx()` for wire submission, `gate2pipe[]` and `pipes[]` state in `struct nfc_hci_dev`, wait queues for sync completion, and HCI constants from `hci.h` / `<net/nfc/hci.h>`.
- Integration role: this is the command-side façade used by higher HCI core/device bring-up paths and driver callbacks; it translates gate-oriented requests into pipe-oriented HCP traffic and maintains software pipe mappings after create/open/delete flows.
- Risks: synchronous `wait_event()` has no explicit local timeout and depends on the async completion path/timer machinery elsewhere; `nfc_hci_set_param()` does per-call heap copy because the index is prepended in software; `nfc_hci_create_pipe()` trusts response layout/length beyond transport success; cleanup on open failure after pipe creation is best-effort and can leave inconsistent remote state.
- Study notes: follow `nfc_hci_send_cmd()` into `hcp.c` and `core.c` to see how request queuing, timeout, and response dispatch complete the round trip.
