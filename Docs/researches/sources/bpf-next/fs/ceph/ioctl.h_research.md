# Research: sources/bpf-next/fs/ceph/ioctl.h

Source group: `group-003554-2658e4007fdb`
Grouped report: `Docs/researches/groups/group-003554-2658e4007fdb_research.md`

## `sources/bpf-next/fs/ceph/ioctl.h`
- Purpose: userspace ioctl ABI definitions for CephFS layout control, datalocation queries, and lazy/sync I/O toggles.
- Important symbols:
  - Magic number: `CEPH_IOCTL_MAGIC`.
  - ABI structs: `struct ceph_ioctl_layout`, `struct ceph_ioctl_dataloc`.
  - Ioctl numbers: `CEPH_IOC_GET_LAYOUT`, `CEPH_IOC_SET_LAYOUT`, `CEPH_IOC_SET_LAYOUT_POLICY`, `CEPH_IOC_GET_DATALOC`, `CEPH_IOC_LAZYIO`, `CEPH_IOC_SYNCIO`.
- ABI notes:
  - Fields use fixed-width integer types and explicit comments on in/out direction.
  - `preferred_osd` is documented obsolete yet preserved in the ABI.
  - `CEPH_IOC_SET_LAYOUT_POLICY` and `CEPH_IOC_SYNCIO` both use ioctl number `5` but different direction/type macros; that is visible and should be checked against intended ABI compatibility.
- Dependencies:
  - Standard Linux ioctl and type headers; `sockaddr_storage` is part of the dataloc payload.
- Integration role:
  - Defines the binary contract consumed by `ioctl.c` and by userspace tools that tune CephFS striping or inspect data placement.
- Risks:
  - This header is ABI-critical: structure layout or command-number changes would break userspace.
  - The reused ioctl number is the main thing to verify when studying compatibility behavior.
- Study notes:
  - Read this together with `ioctl.c`; the header explains intent, while the C file shows which fields are actually honored or ignored.
