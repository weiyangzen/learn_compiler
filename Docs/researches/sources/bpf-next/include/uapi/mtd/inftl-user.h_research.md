# Research: sources/bpf-next/include/uapi/mtd/inftl-user.h

Source group: `group-003886-a978a0396c70`
Grouped report: `Docs/researches/groups/group-003886-a978a0396c70_research.md`

## `sources/bpf-next/include/uapi/mtd/inftl-user.h`
Exports packed on-flash metadata layouts for INFTL media: OOB/BCl/unit headers, unit tail, partition records, and media header constants like `OSAK_VERSION`, `PERCENTUSED`, and `SECTORSIZE`. Dependencies are minimal (`<linux/types.h>`), but `__attribute__((packed))` is critical because these structs map directly to persistent flash bytes. Study this as a disk-format header, not an ioctl ABI; risks are endianness/packing assumptions and ambiguity between `inftl_unithead1` and `inftl_unithead2` variants inside the `union inftl_uci`.
