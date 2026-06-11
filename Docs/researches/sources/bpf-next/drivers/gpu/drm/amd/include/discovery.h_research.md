# Research: sources/bpf-next/drivers/gpu/drm/amd/include/discovery.h

Source group: `group-001573-5025941a3a36`
Grouped report: `Docs/researches/groups/group-001573-5025941a3a36_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/discovery.h`
- Purpose: wire-format definitions for AMD IP discovery and related firmware tables. This is ABI-critical parsing metadata for binary blobs emitted by PSP/firmware.
- Important symbols/configuration: signatures such as `BINARY_SIGNATURE`, `DISCOVERY_TABLE_SIGNATURE`, `HARVEST_TABLE_SIGNATURE`; enum `table`; packed structs `binary_header`, `binary_header_v2`, `ip_discovery_header`, `ip`, `ip_v3`, `ip_v4`, `gc_info_v*`, `harvest_table`, `mall_info_v*`, `vcn_info_v1_0`, `nps_info_v1_0`. `ip_discovery_header` version 4 adds `base_addr_64_bit`; `ip_v4` uses a packed union of 32-bit and 64-bit flexible arrays.
- Dependencies/integration: relies on kernel-style integer types and helpers such as `DECLARE_FLEX_ARRAY` and `__counted_by`, even though no includes are shown here. Downstream parsers must branch on table version and endianness macros (`__BIG_ENDIAN`, `LITTLEENDIAN_CPU`, `BIGENDIAN_CPU`) when interpreting packed bitfields and flexible arrays.
- Risks: very high ABI sensitivity. `#pragma pack(1)` means field order and exact widths matter. Bitfield layout differs by endianness macro. `binary_header_v2` and `ip_v4` are variable-length structures, so size computation must use runtime counts, not `sizeof` alone. Misreading `base_addr_64_bit` would corrupt table walking.
- Study notes: this file effectively defines the contract between firmware discovery blobs and the driver. Start with `binary_header[_v2]` -> `table_info` -> `ip_discovery_header` -> per-die `die_header` -> `ip[_v3/_v4]`. The `gc_info_*` families show how feature tables evolve without breaking prior versions.
