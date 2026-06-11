# Research: sources/bpf-next/fs/udf/super.c

Source group: `group-003680-d3a5df2c4ef6`
Grouped report: `Docs/researches/groups/group-003680-d3a5df2c4ef6_research.md`

## `sources/bpf-next/fs/udf/super.c`
- **Purpose:** UDF filesystem mount, remount, teardown, descriptor-sequence discovery, partition-map loading, LVID handling, mount option parsing, and `statfs`.
- **Key symbols:** `udf_fill_super()` is the main mount pipeline; `udf_parse_param()` handles mount options such as `bs`, `novrs`, `adinicb`, `uid/gid`, `iocharset`; `udf_check_vsd()`, `udf_scan_anchors()`, `udf_process_sequence()` discover the volume; `udf_load_logicalvol()`, `udf_load_partdesc()`, `udf_load_vat()`, `udf_load_metadata_files()` populate runtime structures; `udf_open_lvid()/udf_close_lvid()` manage integrity state and dirty tracking.
- **Dependencies / integration:** Central consumer of almost all UDF helpers: tagged reads from `misc.c`, partition translation from `partition.c`, timestamp conversion from `udftime.c`, filename conversion for volume IDs from `unicode.c`, inode ops from other modules, and structure definitions from `osta_udf.h` / `ecma_167.h`.
- **Risks / study notes:** Read-write mounting is aggressively refused when descriptors imply unsupported semantics (`RW_INCOMPAT`, virtual partitions, invalid domain identifiers, missing/damaged LVID). Descriptor traversal has explicit nesting caps (`UDF_MAX_TD_NESTING`, `UDF_MAX_LVID_NESTING`) to resist corrupted media loops. This file is the best entry point for understanding the whole UDF runtime model.
