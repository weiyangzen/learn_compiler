# Research: sources/bpf-next/samples/qmi/qmi_sample_client.c

Source group: `group-004181-831a7966c657`
Grouped report: `Docs/researches/groups/group-004181-831a7966c657_research.md`

## `sources/bpf-next/samples/qmi/qmi_sample_client.c`
- Purpose / key symbols: in-kernel QMI client sample that defines request/response message layouts (`test_*_msg_v01`), QMI element-info tables for TLV encoding/decoding, debugfs write handlers `ping_write` and `data_write`, and a lookup-driven platform-device model for discovered QRTR/QMI servers.
- Dependencies / integration / risks / study notes: depends on QRTR sockets, QMI core helpers (`qmi_handle_init`, `qmi_send_request`, `qmi_txn_wait`), debugfs, and platform bus plumbing; integrates by creating one `platform_device` per discovered test service and one debugfs directory per `node:port`; visible risks: `debugfs_create_file(..., sample, ...)` pairs with handlers that cast `file->private_data` to `struct qmi_handle *`, which does not match the stored object, and `qmi_sample_handlers[0].decoded_size` is set to `sizeof(struct test_ping_req_msg_v01)` while the decoder table is for the response type, so the sample is especially worth studying for API shape but not as bug-free reference code.
