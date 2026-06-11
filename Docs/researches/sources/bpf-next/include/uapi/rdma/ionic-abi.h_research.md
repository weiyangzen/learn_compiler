# Research: sources/bpf-next/include/uapi/rdma/ionic-abi.h

Source group: `group-003886-a978a0396c70`
Grouped report: `Docs/researches/groups/group-003886-a978a0396c70_research.md`

## `sources/bpf-next/include/uapi/rdma/ionic-abi.h`
AMD/Pensando Ionic RDMA ABI: context, address-handle, CQ/QP/SRQ request-response structs plus feature macros for expanded doorbells (`IONIC_EXPDB_*`) and CMB behavior (`IONIC_CMB_*`). The `ionic_qdesc` abstraction concentrates queue address/size/mask/stride parameters reused by CQ/QP/SRQ requests. Integration role is queue and doorbell description for the provider; risks are compact bitmask-driven behavior and that several fields are opaque hardware contract values rather than self-describing protocol elements.
