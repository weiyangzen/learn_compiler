# Research: sources/bpf-next/drivers/net/dsa/sja1105/sja1105_static_config.h

Source group: `group-002377-e4315d631945`
Grouped report: `Docs/researches/groups/group-002377-e4315d631945_research.md`

## `sources/bpf-next/drivers/net/dsa/sja1105/sja1105_static_config.h`
- Purpose: shared ABI header for SJA1105/SJA1110 static configuration. It defines packed entry sizes, block IDs/indexes, table limits, device IDs/part numbers, per-table C structs, and the public packing/validation APIs.
- Important symbols/configuration: `BLKID_*` and `enum sja1105_blk_idx` map firmware block IDs to compact internal indices; `SJA1105_*_SIZE_*` and `SJA1105_MAX_*` constants define the binary layout contract; structs like `sja1105_general_params_entry`, `sja1105_l2_lookup_entry`, `sja1105_vl_lookup_entry`, `sja1105_table_ops`, `sja1105_static_config` are the core schema.
- Dependencies/integration: includes `linux/packing.h` because callers use `enum packing_op`; exported `*_table_ops[]` arrays let chip-specific probe code choose the correct serializer set.
- Risks: many structs are multi-generation unions with fields only valid on certain chips, so misuse is easy unless paired with the correct `table_ops`. Arrays are often sized to `SJA1105_MAX_NUM_PORTS` even when older chips use 5 ports. CBS-related constants/indexes exist here, but no corresponding packing/ops are visible in this prompt.
- Study notes: this header is the authoritative schema for the packed switch configuration image; most `.c` logic is table management around these definitions.
