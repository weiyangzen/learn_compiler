# Research: sources/bpf-next/drivers/net/dsa/sja1105/sja1105_devlink.c

Source group: `group-002375-a3080e43505c`
Grouped report: `Docs/researches/groups/group-002375-a3080e43505c_research.md`

## `sources/bpf-next/drivers/net/dsa/sja1105/sja1105_devlink.c`
- Purpose: devlink support focused on exposing SJA1105 static configuration snapshots as a devlink region and reporting fixed ASIC identity.
- Important symbols/configuration: `sja1105_static_config_get_max_size()` synthesizes a maximal config length from table ops; `sja1105_region_static_config_snapshot()` allocates a region-sized buffer and serializes the current static config; `sja1105_regions[]` currently defines one region, `"static-config"`.
- Dependencies: DSA devlink helpers, static-config helpers (`sja1105_static_config_init`, `sja1105_static_config_get_length`, `static_config_buf_prepare_for_upload`), and `sja1105_private->info`.
- Integration role: adds operational introspection without altering datapath behavior; setup/teardown helpers are called from the main driver to create and destroy devlink regions.
- Risks: region sizing is dynamic and depends on implemented table ops, so new table implementations change snapshot sizes; snapshot allocates `max_len` but only packs current config length, leaving unused tail bytes in the region buffer.
- Study notes: small file, but useful for understanding how the driver treats “static config” as a first-class serialized artifact distinct from dynamic runtime programming.
