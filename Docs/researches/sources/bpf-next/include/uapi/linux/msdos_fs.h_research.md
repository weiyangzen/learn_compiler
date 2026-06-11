# Research: sources/bpf-next/include/uapi/linux/msdos_fs.h

Source group: `group-003875-fb570dcf50c2`
Grouped report: `Docs/researches/groups/group-003875-fb570dcf50c2_research.md`

## `sources/bpf-next/include/uapi/linux/msdos_fs.h`
- Purpose: FAT/MS-DOS filesystem on-disk layout and ioctl UAPI, covering boot sectors, FSINFO, short/long directory entries, and attribute/cluster constants.
- Important symbols/deps: Major structs are `fat_boot_sector`, `fat_boot_fsinfo`, `msdos_dir_entry`, `msdos_dir_slot`, and `__fat_dirent`; ioctls include `VFAT_IOCTL_READDIR_*` and `FAT_IOCTL_*`; many macros encode FAT12/16/32 EOF/bad/free cluster semantics.
- Integration/risk/study notes: This is raw disk-layout ABI with explicit little-endian fields and flexible unions for FAT16 vs FAT32 BPB extensions; many helper macros assume sector size and entry sizes; study long-name slot layout and FAT32 high-cluster handling closely.
