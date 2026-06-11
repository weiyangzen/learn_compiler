# Research: sources/bpf-next/include/uapi/linux/cec.h

Source group: `group-003868-bd42dbf1e28e`
Grouped report: `Docs/researches/groups/group-003868-bd42dbf1e28e_research.md`

## `sources/bpf-next/include/uapi/linux/cec.h`
Purpose: large UAPI for HDMI CEC adapters, messages, capabilities, logical-address configuration, event delivery, ioctls, and the opcode/operand catalog that userspace tooling can parse. Important symbols: `struct cec_msg`, `struct cec_caps`, `struct cec_log_addrs`, `struct cec_event`, ioctl set `CEC_ADAP_G_*` / `CEC_TRANSMIT` / `CEC_RECEIVE`, many `CEC_MSG_*` and `CEC_OP_*` constants, plus inline helpers such as `cec_msg_init()`, `cec_msg_status_is_ok()`, and role classifiers like `cec_is_switch()`. Dependencies/integration: relies on `linux/types.h`, `linux/string.h`, and ioctl macros expected from surrounding kernel headers; it is the ABI surface for CEC char-device control and also a machine-readable message database for `cec-ctl`-style code generation. Risks/study notes: ABI is heavily bit/flag driven and mixes request/response semantics into the same structs, so callers must respect field ownership (`reply`, `tx_status`, `rx_status`, timestamps); broadcast/reply rules and status interpretation are subtle, and the massive opcode table is data-like but compatibility-critical.
