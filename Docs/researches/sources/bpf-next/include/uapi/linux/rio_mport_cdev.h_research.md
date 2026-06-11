# Research: sources/bpf-next/include/uapi/linux/rio_mport_cdev.h

Source group: `group-003879-88d93267ab35`
Grouped report: `Docs/researches/groups/group-003879-88d93267ab35_research.md`

## `sources/bpf-next/include/uapi/linux/rio_mport_cdev.h`
- Purpose/integration: broader RapidIO master-port char-device UAPI for maintenance transactions, doorbells/portwrites, inbound/outbound mapping, DMA memory, transfers, async waits, and device add/remove.
- Key symbols/deps: depends on `linux/ioctl.h` and `linux/types.h`; defines many capability flags, properties/event/filter/mapping/DMA/transfer structs, enums for sync/dir/exchange methods, and a large ioctl table under magic `'m'`.
- Risks/study notes: several structs pass userspace addresses and handles as `__u64`, so pointer-width correctness matters; transfer semantics are rich and rely heavily on comments for meaning, especially around exchange methods and async completion.
