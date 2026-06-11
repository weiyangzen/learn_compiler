# Research: sources/bpf-next/samples/acrn/vm-sample.c

Source group: `group-004178-c24caf4d9b10`
Grouped report: `Docs/researches/groups/group-004178-c24caf4d9b10_research.md`

## `sources/bpf-next/samples/acrn/vm-sample.c`
Userspace sample that opens `/dev/acrn_hsm`, creates a VM, maps 1 MiB of guest RAM, copies in `guest16`, sets BSP registers, creates an IOREQ client, starts the VM, and services simple port-IO requests until SIGINT. Key symbols are `ACRN_IOCTL_*`, the aligned `io_request_page`, `guest16[]`, and global `vmid`/`vcpu_num`/`hsm_fd`; dependencies are Linux ACRN UAPI structs from `<linux/acrn.h>` and POSIX memory/signal/ioctl APIs. Integration role is demonstrative control-plane code for running a minimal guest in a Service VM. Risks are sparse error handling, global mutable state, unchecked ioctl return values after startup, and simplistic IOREQ processing that only handles `ACRN_IOREQ_TYPE_PORTIO`.
