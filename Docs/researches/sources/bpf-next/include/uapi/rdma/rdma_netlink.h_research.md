# Research: sources/bpf-next/include/uapi/rdma/rdma_netlink.h

Source group: `group-003886-a978a0396c70`
Grouped report: `Docs/researches/groups/group-003886-a978a0396c70_research.md`

## `sources/bpf-next/include/uapi/rdma/rdma_netlink.h`
Defines RDMA netlink families, groups, type helpers, iWARP port mapper opcodes/attributes, local service headers/attributes, and the large `rdma_nldev_*` command/attribute enum space for RDMA device/resource/stat management. Important symbols are `RDMA_NL_GET_*` macros, `IWPM_UABI_VERSION[_MIN]`, `rdma_ls_resolve_header`, and the many `RDMA_NLDEV_ATTR_*` IDs. Integration role is netlink-based discovery/control/monitoring outside char-device ioctls; risks are enum-value ABI permanence, nested-attribute contract complexity, and mixed endianness expectations across attribute payloads.
