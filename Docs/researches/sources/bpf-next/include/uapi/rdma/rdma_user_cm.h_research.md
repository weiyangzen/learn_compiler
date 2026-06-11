# Research: sources/bpf-next/include/uapi/rdma/rdma_user_cm.h

Source group: `group-003886-a978a0396c70`
Grouped report: `Docs/researches/groups/group-003886-a978a0396c70_research.md`

## `sources/bpf-next/include/uapi/rdma/rdma_user_cm.h`
Userspace RDMA CM ABI: command IDs, command header, create/destroy/bind/resolve/connect/listen/accept/reject/disconnect/query/join-mcast/get-event/set-option payloads, and event response unions. Dependencies include socket headers plus `ib_user_verbs.h` and `ib_user_sa.h` because CM exposes AH attrs, path/service records, and private data blocks. Integration role is connection-management control plane for RDMA apps; risks are many variable-size sockaddr/private-data paths, event union interpretation, and ABI pressure from command numbering and fixed `RDMA_MAX_PRIVATE_DATA`.
