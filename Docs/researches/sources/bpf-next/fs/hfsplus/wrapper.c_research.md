# Research: sources/bpf-next/fs/hfsplus/wrapper.c

Source group: `group-003593-08727bca860e`
Grouped report: `Docs/researches/groups/group-003593-08727bca860e_research.md`

## `sources/bpf-next/fs/hfsplus/wrapper.c`
- Purpose: mount-time discovery of an HFS+ volume header, including wrapped HFS metadata, partition offsets, and multisession CD session handling.
- Important symbols: `hfsplus_submit_bio()` aligns I/O to `hfsplus_min_io_size(sb)` and uses `bdev_rw_virt`; `hfsplus_read_mdb()` parses HFS wrapper metadata into `struct hfsplus_wd`; `hfsplus_get_last_session()` resolves CD session offsets; `hfsplus_read_wrapper()` is the main probe path.
- Dependencies: block layer (`bdev_rw_virt`, `bdev_nr_sectors`), CD-ROM helpers (`disk_to_cdi`, `cdrom_read_tocentry`, `cdrom_multisession`), HFS+ raw layout constants from `hfsplus_raw.h`, and partition fallback via `hfs_part_find()`.
- Integration role: initializes `hfsplus_sb_info` fields such as `min_io_size`, volume-header buffers, allocation block size, `blockoffset`, `part_start`, `sect_count`, and `fs_shift`, which the rest of HFS+ mount/runtime logic depends on.
- Risks/study notes: repeated `goto reread` path rewrites `part_start/part_size` based on wrapper or partition discovery; correctness depends on block-size power-of-two assumptions and valid secondary header match. Failure cleanup frees only allocated header buffers, so mount sequencing matters.
