# Research: sources/bpf-next/include/uapi/linux/qrtr.h

Source group: `group-003879-88d93267ab35`
Grouped report: `Docs/researches/groups/group-003879-88d93267ab35_research.md`

## `sources/bpf-next/include/uapi/linux/qrtr.h`
- Purpose/integration: socket-address and control-packet UAPI for QRTR messaging.
- Key symbols/deps: depends on `linux/socket.h` and `linux/types.h`; defines broadcast/control port constants, `struct sockaddr_qrtr`, packet type enum, and packed `struct qrtr_ctrl_pkt`.
- Risks/study notes: control-packet union members are little-endian fields; userspace must discriminate packet format via command/type rather than raw union access.
