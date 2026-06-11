# Research: sources/bpf-next/drivers/infiniband/hw/efa/efa_com_cmd.h

Source group: `group-001978-0f6dd19c8e30`
Grouped report: `Docs/researches/groups/group-001978-0f6dd19c8e30_research.md`

## `sources/bpf-next/drivers/infiniband/hw/efa/efa_com_cmd.h`
This header defines the driver-internal typed request/response layer used by `efa_com_cmd.c` and the verbs/probe paths. Key pieces are parameter/result structs for QP, CQ, MR, AH, PD, UAR, device attributes, hardware hints, and stats, plus exported prototypes like `efa_com_create_qp()`, `efa_com_get_device_attr()`, and `efa_com_set_aenq_config()`. It depends on `efa_com.h` and the admin-feature enums/command structs declared there; the main study value is mapping each field here to the corresponding firmware command field, with attention to fixed-size inline PBL arrays, bitfields in `u8`, and duplicated metadata like `page_num`.
