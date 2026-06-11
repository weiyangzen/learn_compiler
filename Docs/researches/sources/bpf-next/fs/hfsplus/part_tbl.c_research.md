# Research: sources/bpf-next/fs/hfsplus/part_tbl.c

Source group: `group-003592-b8f080ba6191`
Grouped report: `Docs/researches/groups/group-003592-b8f080ba6191_research.md`

## `sources/bpf-next/fs/hfsplus/part_tbl.c`
- Parses legacy Macintosh partition maps to locate the HFS/HFS+ partition start and size before normal mount processing.
- Important symbols: on-disk `struct new_pmap` and `struct old_pmap`; parsers `hfs_parse_old_pmap()`, `hfs_parse_new_pmap()`, exported `hfs_part_find()`.
- Dependencies/integration: uses `hfsplus_submit_bio()` for sector reads and `hfsplus_min_io_size()` for buffer sizing; `sbi->part` constrains selection of a specific partition entry.
- Risks/study notes: matching is very literal (`"Apple_HFS"` in new map, `"TFS1"` in old map); iteration assumes 512-byte partition entries and contiguous map blocks; bad media or unusual partition types fall back to `-ENOENT`, so mount behavior depends on wrapper/super code handling that cleanly.
