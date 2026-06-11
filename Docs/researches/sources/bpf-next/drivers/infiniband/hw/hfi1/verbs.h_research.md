# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/verbs.h

Source group: `group-001986-ddc6f067156c`
Grouped report: `Docs/researches/groups/group-001986-ddc6f067156c_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/verbs.h`
- Purpose: main HFI1 verbs private header; defines transport constants, HFI1-specific QP private state, packet/header structs, send-state structs, helpers, and prototypes shared across the verbs transport implementation.
- Important symbols/configuration: `HFI1_UVERBS_ABI_VERSION`, `HFI1_MAX_RDMA_ATOMIC`, `RC_OP/UC_OP`, `struct hfi1_16b_header`, `struct hfi1_opa_header`, `struct hfi1_ahg_info`, `struct hfi1_qp_priv`, `struct hfi1_pkt_state`, PSN helpers `cmp_psn()/mask_psn()/delta_psn()`, TID flow helpers `full_flow_psn()`, and the exported function prototypes.
- Dependencies: Linux kernel primitives, RDMA headers, HFI1 `iowait.h`, `tid_rdma.h`, `opfn.h`, and many core driver types forward-declared here.
- Integration role: the shared contract for `verbs.c`, `uc.c`, `ud.c`, RC/TID-RDMA code elsewhere, and trace headers that need access to private transport state.
- Risks/study notes: `struct hfi1_qp_priv` packs many state machines into one object; trace code and send/receive logic depend on the exact meaning of these fields. `PSN_MASK` is 31 bits here, while some paths also mention extended PSN support, so PSN handling must be read in conjunction with capability checks in the `.c` files.
