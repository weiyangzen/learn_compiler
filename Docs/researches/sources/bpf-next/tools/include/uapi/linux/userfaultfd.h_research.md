# Research: sources/bpf-next/tools/include/uapi/linux/userfaultfd.h

Source group: `group-004423-a2a3f4606e29`
Grouped report: `Docs/researches/groups/group-004423-a2a3f4606e29_research.md`

## `sources/bpf-next/tools/include/uapi/linux/userfaultfd.h`
- Purpose: full userspace ABI for `userfaultfd(2)` including API negotiation, features, event message layout, and range-management ioctls.
- Important symbols: `UFFD_API`, feature and ioctl bitmasks, ioctl command numbers `UFFDIO_*`, `struct uffd_msg`, `uffdio_api/register/range/copy/zeropage/writeprotect/continue/poison/move`, `UFFD_USER_MODE_ONLY`.
- Dependencies: `<linux/types.h>`; ioctl helpers assumed via consumer includes.
- Integration role: enables userspace pagers, live migration, postcopy, memory tracking, and advanced VM tooling to service faults from user space.
- Risks: comments note some historical `_IOR/_IOW` direction quirks; many operations are negotiated by feature bits and range ioctls masks; packed event struct and mode flags are ABI-critical.
- Study notes: this file is unusually self-documenting and effectively specifies protocol/state machine expectations between userspace and kernel.
