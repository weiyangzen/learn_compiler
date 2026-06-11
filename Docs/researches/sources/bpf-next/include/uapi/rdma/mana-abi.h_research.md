# Research: sources/bpf-next/include/uapi/rdma/mana-abi.h

Source group: `group-003886-a978a0396c70`
Grouped report: `Docs/researches/groups/group-003886-a978a0396c70_research.md`

## `sources/bpf-next/include/uapi/rdma/mana-abi.h`
Microsoft MANA ABI provides compact CQ/QP/WQ/RSS create payloads and responses, plus an RC-QP variant. Dependencies include `<rdma/ib_user_ioctl_verbs.h>` for generic verbs context. Integration role is queue provisioning and RSS setup for the provider; risks are fixed-size RSS response arrays (`entries[64]`), provider-specific meaning of queue IDs/ports, and sparse documentation around reserved fields and flag evolution.
