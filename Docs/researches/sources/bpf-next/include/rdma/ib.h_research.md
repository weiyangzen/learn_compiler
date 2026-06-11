# Research: sources/bpf-next/include/rdma/ib.h

Source group: `group-003842-83cfb21e1d25`
Grouped report: `Docs/researches/groups/group-003842-83cfb21e1d25_research.md`

## `sources/bpf-next/include/rdma/ib.h`
Purpose: minimal InfiniBand sockaddr/address helpers plus a guard for legacy file-descriptor based APIs. Important symbols: `struct ib_addr`, `struct sockaddr_ib`, inline helpers `ib_addr_any()`, `ib_addr_loopback()`, `ib_addr_set()`, `ib_addr_cmp()`, and `ib_safe_file_access()` which allows legacy write()-driven ioctl-style APIs only when `filp->f_cred == current_cred()`. Dependencies/integration: used by RDMA address-family code and any user API still relying on file writes. Risks are that this header encodes a security boundary in one inline helper and assumes network-order comparisons; study note: `ib_safe_file_access()` is the highest-signal part because it documents why legacy write-based control paths are constrained.
