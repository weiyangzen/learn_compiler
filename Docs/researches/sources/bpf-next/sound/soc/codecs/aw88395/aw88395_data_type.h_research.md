# Research: sources/bpf-next/sound/soc/codecs/aw88395/aw88395_data_type.h

Source group: `group-004273-8ddbf24617a2`
Grouped report: `Docs/researches/groups/group-004273-8ddbf24617a2_research.md`

## `sources/bpf-next/sound/soc/codecs/aw88395/aw88395_data_type.h`
- Schema header for the ACF/profile binary format: defines header versions, device/default-entry types, section kinds, profile kinds/status, and the in-memory structures used while parsing firmware/config blobs (`aw_cfg_hdr`, `aw_cfg_dde{,_v1}`, `aw_prof_desc`, `aw_prof_info`).
- Integration role is binary ABI description shared by the parser and device-loader paths; `ACF_FILE_ID`, `hdr_version`, `data_type`, `data_offset`, and per-profile `sec_desc[]` are the key fields to follow. Risk/study note: these layouts are effectively wire-format contracts, so field widths/order matter more than normal C struct convenience.
