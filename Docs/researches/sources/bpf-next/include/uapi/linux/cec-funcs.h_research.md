# Research: sources/bpf-next/include/uapi/linux/cec-funcs.h

Source group: `group-003867-5f56a603ebe5`
Grouped report: `Docs/researches/groups/group-003867-5f56a603ebe5_research.md`

## `sources/bpf-next/include/uapi/linux/cec-funcs.h`
Helper layer on top of `linux/cec.h` that builds and decodes HDMI CEC message payloads using static inline functions. Important content is the large family of `cec_msg_*` and `cec_ops_*` helpers, plus operand structs like `cec_op_digital_service_id`, `cec_op_record_src`, `cec_op_tuner_device_info`, and `cec_op_ui_command`; these functions set `msg->len`, fill `msg->msg[]`, sometimes mark broadcasts, and optionally set expected reply opcodes. Dependency is `linux/cec.h`; integration is with both kernel and userspace code that wants message construction/parsing without reimplementing per-opcode byte packing. Main risks are buffer-length assumptions and helper correctness: several routines depend on exact operand counts, BCD encoding, and reply semantics, so anyone studying behavior should cross-check message lengths and operand parsing paths carefully.
