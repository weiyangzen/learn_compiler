# Research: sources/bpf-next/fs/fat/fat_test.c

Source group: `group-003583-a578be380ba5`
Grouped report: `Docs/researches/groups/group-003583-a578be380ba5_research.md`

## `sources/bpf-next/fs/fat/fat_test.c`
- Purpose: KUnit coverage for FAT checksum and timestamp conversion/truncation helpers.
- Important symbols: `fat_checksum_test()`, parameterized `fat_time_fat2unix_test()`, `fat_time_unix2fat_test()`, clamp tests, `fat_time_unix2fat_no_csec_test()`, and `fat_truncate_atime_test()`. Testcase tables encode boundary dates, leap years, timezone offsets, odd-second VFAT centiseconds, and truncation semantics.
- Dependencies: only visible dependency is `fat.h`, but exercised functions are exported from `misc.c`: `fat_checksum()`, `fat_time_fat2unix()`, `fat_time_unix2fat()`, `fat_truncate_atime()`.
- Integration role: validates the most format-sensitive pure logic in the FAT core without needing mounted filesystems or block devices. This is especially useful because many runtime paths depend on these conversions for inode timestamps and on-disk directory entries.
- Risks: coverage is intentionally narrow; no tests here exercise directory parsing, cluster allocation, or mount-option parsing. The fake superblock setup only initializes timezone fields, so failures elsewhere would not surface.
- Study notes: the tables double as executable documentation for FAT’s valid time range and timezone interpretation. The clamp tests show explicit saturation behavior outside 1980-2107.
