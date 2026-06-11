# Research: sources/elfutils/libelf/common.h

Source group: `group-004714-ac5f4814affd`
Grouped report: `Docs/researches/groups/group-004714-ac5f4814affd_research.md`

## `sources/elfutils/libelf/common.h`
Shared low-level helpers for libelf: `determine_kind` identifies archive vs ELF buffers, `allocate_elf` initializes descriptors and locks, recursive child lock helpers walk archive members, `CONVERT`/`CONVERT_TO` endian-swap macros operate in place, and `MY_ELFDATA` reflects host endianness. This is central infrastructure for descriptor lifetime, locking, and byte-order handling; study notes are that refcounts and locks are initialized here and archive child locking is explicitly recursive.
