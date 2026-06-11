# Research: sources/bpf-next/fs/ntfs/Makefile

Source group: `group-003629-3f8d6fd67f9c`
Grouped report: `Docs/researches/groups/group-003629-3f8d6fd67f9c_research.md`

## `sources/bpf-next/fs/ntfs/Makefile`
Build recipe for the NTFS driver, collecting many implementation objects into `ntfs.o` and adding `-DDEBUG` when `CONFIG_NTFS_DEBUG` is enabled. The file shows that `aops.o` participates in a larger driver with iomap, compression, logging, sysctl, quota, and metadata handling pieces. Integration role is useful for scoping dependencies: `aops.c` is only one address-space/I/O slice of a multi-file filesystem implementation.
