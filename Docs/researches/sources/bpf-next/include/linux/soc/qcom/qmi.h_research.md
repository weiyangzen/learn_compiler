# Research: sources/bpf-next/include/linux/soc/qcom/qmi.h

Source group: `group-003813-b8b924539ea2`
Grouped report: `Docs/researches/groups/group-003813-b8b924539ea2_research.md`

## `sources/bpf-next/include/linux/soc/qcom/qmi.h`
- Purpose: generic Qualcomm QMI helper library API, including wire format, schema description, transport context, transactions, and service discovery.
- Important symbols: `struct qmi_header`, message type constants, schema descriptors `struct qmi_elem_info`, common result/error codes, service IDs, `struct qmi_handle`, `struct qmi_txn`, `struct qmi_msg_handler`, and all init/send/encode/decode/txn APIs.
- Dependencies/integration: built on QRTR sockets, workqueues, IDR-based transaction tracking, and callback-driven lookup/server management.
- Risks/study notes: `qmi_elem_info` is the key encode/decode schema ABI; mistakes there corrupt message layout silently. Incoming-message handling can bypass normal decoding via `ops.msg_handler`, so integration paths can diverge.
