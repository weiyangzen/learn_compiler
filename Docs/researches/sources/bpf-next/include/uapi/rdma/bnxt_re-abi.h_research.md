# Research: sources/bpf-next/include/uapi/rdma/bnxt_re-abi.h

Source group: `group-003886-a978a0396c70`
Grouped report: `Docs/researches/groups/group-003886-a978a0396c70_research.md`

## `sources/bpf-next/include/uapi/rdma/bnxt_re-abi.h`
Broadcom NetXtreme-E RoCE provider ABI for uverbs extensions: context/CQ/QP/SRQ request-response structs, capability masks, and driver-namespace object/method/attribute IDs built on `UVERBS_ID_NS_SHIFT`. Dependencies are `<linux/types.h>` and `<rdma/ib_user_ioctl_cmds.h>`. Integration role is vendor-specific expansion on top of generic RDMA verbs; risks are comp-mask-driven extensibility, packed/aligned struct requirements (`bnxt_re_pd_resp`), and the need to keep enum IDs stable because they are part of ioctl object namespaces.
