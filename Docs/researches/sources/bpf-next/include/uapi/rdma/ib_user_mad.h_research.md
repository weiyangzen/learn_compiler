# Research: sources/bpf-next/include/uapi/rdma/ib_user_mad.h

Source group: `group-003886-a978a0396c70`
Grouped report: `Docs/researches/groups/group-003886-a978a0396c70_research.md`

## `sources/bpf-next/include/uapi/rdma/ib_user_mad.h`
Userspace MAD ABI: packet headers (`ib_user_mad_hdr_old` and `ib_user_mad_hdr`), variable-length MAD container, and registration request formats (`ib_user_mad_reg_req`, `ib_user_mad_reg_req2`). Important details are the old/new header split around `pkey_index`, the `packed_ulong` workaround for method-mask compatibility, and the `IB_USER_MAD_USER_RMPP` registration flag. Integration role is low-level management datagram send/receive through `/dev/infiniband/umad`; risks are big-endian field handling, compat-ioctl complexity, and subtle layout constraints preserved for historical binaries.
