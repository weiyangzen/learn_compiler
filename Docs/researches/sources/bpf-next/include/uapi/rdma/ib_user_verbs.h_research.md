# Research: sources/bpf-next/include/uapi/rdma/ib_user_verbs.h

Source group: `group-003886-a978a0396c70`
Grouped report: `Docs/researches/groups/group-003886-a978a0396c70_research.md`

## `sources/bpf-next/include/uapi/rdma/ib_user_verbs.h`
Legacy write()-based uverbs ABI: command IDs, core request/response structs for device/port/CQ/QP/SRQ/MR/AH/flow/WQ operations, work request and completion layouts, and many generic capability enums. Important symbols include `IB_USER_VERBS_ABI_VERSION`, `ib_uverbs_cmd_hdr`, `ib_uverbs_query_device_resp`, `ib_uverbs_wc`, `ib_uverbs_create_qp[_resp]`, and `ib_uverbs_flow_attr`; it is the base dependency for many provider ABIs. Integration role is the historical main userspace/kernel verbs contract; risks are enormous ABI surface, 32/64-bit layout constraints, flexible-array command payloads, and coexistence with newer ioctl-based uverbs.
