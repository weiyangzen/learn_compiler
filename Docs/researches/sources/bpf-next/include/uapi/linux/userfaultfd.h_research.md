# Research: sources/bpf-next/include/uapi/linux/userfaultfd.h

Source group: `group-003882-36b6e683c50c`
Grouped report: `Docs/researches/groups/group-003882-36b6e683c50c_research.md`

## `sources/bpf-next/include/uapi/linux/userfaultfd.h`
Extensive userfaultfd ABI for userspace page-fault handling. It defines API/feature/ioctl bitmasks, ioctl command numbers, read-event struct `uffd_msg`, event/flag constants, and the family of range/action structs (`uffdio_api`, `uffdio_register`, `uffdio_copy`, `uffdio_zeropage`, `uffdio_writeprotect`, `uffdio_continue`, `uffdio_poison`, `uffdio_move`). It depends on `<linux/types.h>` and integrates with advanced VM user-space pagers, live migration, postcopy, WP/minor-fault handling, and `/dev/userfaultfd`. Risks are substantial: feature negotiation is mandatory, many mode bits interact subtly, comments document write-only tail fields for compat, and misuse can break VM correctness or race wake/fault resolution paths.
