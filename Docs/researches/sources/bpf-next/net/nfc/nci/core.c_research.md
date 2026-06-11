# Research: sources/bpf-next/net/nfc/nci/core.c

Source group: `group-004119-c226849b3474`
Grouped report: `Docs/researches/groups/group-004119-c226849b3474_research.md`

## `sources/bpf-next/net/nfc/nci/core.c`
- Purpose: main NCI device runtime for request serialization, device open/close, command/data workqueues, NFC op integration, connection tracking, and driver-facing APIs.
- Important symbols: request machinery `nci_request` / `__nci_request` / `nci_req_complete`; device bring-up/teardown `nci_open_device` / `nci_close_device`; request builders for reset/init/discover/select/deactivate/config/NFCEE/connection ops; TX/RX workers `nci_cmd_work`, `nci_tx_work`, `nci_rx_work`; public alloc/register/free/recv/send/send_cmd APIs.
- Dependencies: uses NCI wire helpers from other files, driver ops in `struct nci_ops`, NFC core APIs, workqueues/timers/completions, and optional HCI-over-NCI support via `nci_hci_allocate`.
- Integration role: this is the NCI subsystem hub: it exposes `struct nfc_ops` to the NFC core, serializes controller commands, manages logical connections/credits, and dispatches received frames to response/notification/data handlers.
- Risks: request status/result fields are global per-device and rely on `req_lock` for serialization; open/close paths manipulate flags, timers, queues, and multiple workqueues and are sensitive to teardown races; `nci_valid_size()` intentionally rejects most zero-length control payloads except proprietary notifications; some cleanup paths preserve only `NCI_UNREG`, so driver state must tolerate abrupt reset.
- Study notes: tracing `nci_open_device()` gives the full initialization sequence: driver open, optional init/setup hooks, `CORE_RESET`, `CORE_INIT`, post-setup, discover map, then `NCI_UP`.
