# Research: sources/bpf-next/drivers/net/dsa/sja1105/sja1105_static_config.c

Source group: `group-002377-e4315d631945`
Grouped report: `Docs/researches/groups/group-002377-e4315d631945_research.md`

## `sources/bpf-next/drivers/net/dsa/sja1105/sja1105_static_config.c`
- Purpose: silicon-specific serializer/deserializer for SJA1105/SJA1110 “static config” tables. It turns in-memory table structs into packed switch binary format, computes per-header/per-table CRCs, validates table presence/size constraints, and owns the per-chip `sja1105_table_ops[]` compatibility matrices.
- Important symbols: `sja1105_pack`/`unpack`/`packing` wrap `linux/packing.h` with the SJA quirk `QUIRK_LSW32_IS_FIRST`; `sja1105_crc32` computes little-endian Ethernet CRC over big-endian u32 words; the many `*_entry_packing()` functions encode exact bit layouts for each table/chip family; `sja1105_static_config_check_valid`, `sja1105_static_config_pack`, `sja1105_static_config_get_length`, `sja1105_static_config_init/free`, `sja1105_table_delete_entry/resize` are the main lifecycle helpers.
- Dependencies/integration: depends on the struct/size definitions in `sja1105_static_config.h`, Linux CRC32 and allocation helpers, and is the packing backend consumed by higher-level TAS/VL code when it rebuilds `priv->static_config.tables[]`.
- Risks: this file is extremely bit-offset sensitive; family variants often share the same struct but use different field positions/widths. `sja1105_table_delete_entry()` checks `i > entry_count` rather than `i >= entry_count`, so `i == entry_count` incorrectly decrements the table. Some APIs intentionally mutate inputs (`sja1105_table_header_pack_with_crc()` updates `hdr->crc`).
- Study notes: the big structural idea is “one generic table model, many chip-specific packing functions.” The tail of the file is effectively the dispatch table from chip generation to packing ABI.
