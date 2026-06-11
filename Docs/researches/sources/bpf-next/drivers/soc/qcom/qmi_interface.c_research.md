# Research: sources/bpf-next/drivers/soc/qcom/qmi_interface.c

Source group: `group-003292-1fbd472e4e92`
Grouped report: `Docs/researches/groups/group-003292-1fbd472e4e92_research.md`

## `sources/bpf-next/drivers/soc/qcom/qmi_interface.c`
- Purpose: QRTR-backed QMI transport and transaction manager for clients and servers.
- Important symbols/configuration: `qmi_handle_init()` sets up socket, workqueue, receive buffer, IDR-backed transactions, lookup/service lists, and callbacks. Public APIs include `qmi_add_lookup`, `qmi_add_server`, transaction init/wait/cancel, handle release, and send helpers for request/response/indication.
- Dependencies: AF_QIPCRTR sockets, QRTR control packet format, workqueues, IDR, kernel send/recvmsg, and `qmi_encdec.c` for message encoding/decoding.
- Integration role: core messaging runtime beneath QMI-based drivers such as the PD mapper. It multiplexes control-plane discovery with data-plane request/response handling.
- Risks: `qmi_handle_release()` assumes `qmi->sock` is valid and dereferences it before lock; callers must not release partially initialized handles. `qmi_txn_wait()` always removes the transaction after completion/timeout, so handlers must finish before releasing the lock.
- Study notes: QRTR name service resets surface as `-ENETRESET`; the code recreates the socket, notifies clients, then re-registers lookups/services. Responses can either auto-decode into a transaction buffer or route through a handler.
