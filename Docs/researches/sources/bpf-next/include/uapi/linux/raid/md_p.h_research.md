# Research: sources/bpf-next/include/uapi/linux/raid/md_p.h

Source group: `group-003879-88d93267ab35`
Grouped report: `Docs/researches/groups/group-003879-88d93267ab35_research.md`

## `sources/bpf-next/include/uapi/linux/raid/md_p.h`
- Purpose/integration: physical/on-disk Linux MD RAID metadata definitions, including legacy superblock, v1 superblock, disk descriptors, and RAID5 journal/PPL log formats.
- Key symbols/deps: depends on `linux/types.h` and `asm/byteorder.h`; defines superblock sizing/offset macros, disk-state/role bits, `mdp_disk_t`, `mdp_super_t`, helper `md_event()`, v1 `struct mdp_superblock_1`, feature bits, and packed log metadata structs for r5l and PPL.
- Risks/study notes: this is ABI-critical storage metadata with explicit endianness branches and packed layouts; even small field-order changes would break array assembly; comments document subtle reshape/recovery semantics encoded in fields like `delta_disks`, `reshape_position`, and feature bits.
