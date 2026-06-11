# Research: sources/bpf-next/include/ufs/ufs.h

Source group: `group-003888-7885ad20fb5e`
Grouped report: `Docs/researches/groups/group-003888-7885ad20fb5e_research.md`

## `sources/bpf-next/include/ufs/ufs.h`
Purpose: core UFS protocol/device definitions used by the kernel UFS stack, including query IDs, descriptor offsets, device info, and UPIU response structs. Important symbols are the large enum sets and `ufs_dev_info`; study notes: this is not UAPI, uses `static_assert` for wire-structure sizes, and depends on externally defined UPIU/regulator types.
