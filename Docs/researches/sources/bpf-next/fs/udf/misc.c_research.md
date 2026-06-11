# Research: sources/bpf-next/fs/udf/misc.c

Source group: `group-003680-d3a5df2c4ef6`
Grouped report: `Docs/researches/groups/group-003680-d3a5df2c4ef6_research.md`

## `sources/bpf-next/fs/udf/misc.c`
- **Purpose:** Low-level UDF descriptor helpers: extended attribute insertion/lookup, tagged block reads, and tag/CRC/checksum generation.
- **Key symbols:** `udf_add_extendedattr()` grows the inode-resident EA area and updates `extendedAttrHeaderDesc`; `udf_get_extendedattr()` walks EA records safely using `attrLength`; `udf_read_tagged()` validates `tagLocation`, `tagChecksum`, `descVersion`, and descriptor CRC; `udf_update_tag()`, `udf_new_tag()`, `udf_tag_checksum()` centralize on-disk tag maintenance.
- **Dependencies / integration:** Operates on `struct udf_inode_info` (`i_data`, `i_lenEAttr`, `i_lenAlloc`) and UDF superblock state (`s_udfrev`, serial number). Used by higher-level mount / inode / directory code whenever tagged descriptors or EAs are read or rewritten.
- **Risks / study notes:** `udf_add_extendedattr()` has a visible `TODO` for free EA space accounting and only accepts insertion when `loc & 0x01`; EA header validation is minimal before memmoves. `udf_get_extendedattr()` has good bounds checks and is a useful reference for safe on-disk iterator logic.
