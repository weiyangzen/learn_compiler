# Research: sources/bpf-next/include/uapi/linux/adfs_fs.h

Source group: `group-003865-d170ec092894`
Grouped report: `Docs/researches/groups/group-003865-d170ec092894_research.md`

## `sources/bpf-next/include/uapi/linux/adfs_fs.h`
- Purpose: on-disk ADFS disc record layout exposed to userspace.
- Important symbols/configuration: packed `struct adfs_discrecord` describing media geometry, root location, disc size, format version, root size, and bitfields like `log2sharesize` and `big_flag`; offsets/constants `ADFS_DISCRECORD`, `ADFS_DR_OFFSET`, `ADFS_DR_SIZE`.
- Dependencies/integration: depends on `<linux/magic.h>` and little-endian integer types; used by filesystem tooling that reads raw media metadata.
- Risks: packed + aligned struct with bitfields is ABI-sensitive; consumers must respect little-endian fields and fixed on-disk offset `0xc00`.
- Study notes: this is an on-disk schema rather than an ioctl ABI.
