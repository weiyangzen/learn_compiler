# Research: sources/bpf-next/drivers/md/dm-linear.c

Source group: `group-002080-9bacbc7e24f8`
Grouped report: `Docs/researches/groups/group-002080-9bacbc7e24f8_research.md`

## `sources/bpf-next/drivers/md/dm-linear.c`
- Purpose: minimal device-mapper target that remaps a logical range onto one backing device plus fixed sector offset; `struct linear_c` holds `dm_dev *dev` and `sector_t start`.
- Important symbols: `linear_ctr()` parses `<dev_path> <offset>`, acquires the device, and advertises flush/discard/secure-erase/write-zeroes support; `linear_map_sector()` and `linear_map()` do the actual sector translation; `linear_status()` emits table/IMA state.
- Dependencies/integration: built on `dm_target` callbacks, `bio_set_dev()`, `dm_target_offset()`, and optional zoned/DAX hooks (`linear_report_zones`, `linear_dax_*`); `linear_prepare_ioctl()` only forwards ioctls when the mapped target exactly covers the whole underlying device.
- Risks/study notes: logic is intentionally tiny, so correctness hinges on offset arithmetic and exact-size ioctl forwarding; good starting file for understanding how DM targets wire ctor/dtr/map/status and optional feature callbacks.
