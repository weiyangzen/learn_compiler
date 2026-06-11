# Research: sources/bpf-next/include/uapi/rdma/ib_user_sa.h

Source group: `group-003886-a978a0396c70`
Grouped report: `Docs/researches/groups/group-003886-a978a0396c70_research.md`

## `sources/bpf-next/include/uapi/rdma/ib_user_sa.h`
Defines SA-related query payloads shared with userspace: path flags, `ib_path_rec_data`, `ib_user_path_rec`, and `ib_user_service_rec`. Purpose is representing path and service records returned through CM/SA query flows rather than direct device control. Risks are endianness in IB-addressed fields and the fact these structs are transport payloads whose semantics depend on external SA rules not restated here.
