# Research: sources/bpf-next/drivers/net/dsa/sja1105/sja1105_dynamic_config.c

Source group: `group-002376-735ff7cf043f`
Grouped report: `Docs/researches/groups/group-002376-735ff7cf043f_research.md`

## `sources/bpf-next/drivers/net/dsa/sja1105/sja1105_dynamic_config.c`
Purpose: implements the runtime SPI “dynamic configuration” path for SJA1105/SJA1110 switch tables, avoiding full switch resets for supported blocks. It defines per-family packing rules, dispatch tables (`sja1105et_dyn_ops`, `sja1105pqrs_dyn_ops`, `sja1110_dyn_ops`), generic read/write APIs, and the E/T FDB hash helper.

Important symbols/configuration: `struct sja1105_dyn_cmd` models command bits; `enum sja1105_hostcmd` adapts newer HOSTCMD semantics; many `*_cmd_packing` / `*_entry_packing` functions encode family-specific register layouts and command/entry overlap hacks; access flags `OP_READ/WRITE/DEL/SEARCH/VALID_ANYWAY` define per-table capabilities; `SJA1105_MAX_DYN_CMD_SIZE` bounds stack buffers; `sja1105_dynamic_config_read` and `_write` are the public runtime entry points.

Dependencies: relies on `sja1105_packing`/`sja1105_pack`, SPI helpers `sja1105_xfer_buf`, `read_poll_timeout`, table packing helpers from static-config code, `priv->info->dyn_ops`, and `priv->dynamic_config_lock`. Several entry packers reuse types and constants from `sja1105.h`.

Integration role: this is the core abstraction used by higher-level features in `sja1105_main.c`, PTP management route TX, FDB maintenance, VLAN/MAC updates, CBS, mirroring, and some SJA1110 read-only status/config blocks.

Risks: hardware quirks are encoded as explicit hacks, especially L2 lookup, VLAN lookup, management route, and SJA1110 TYPE_ENTRY/VALIDENT translation; wrong bit offsets or wrong `packed_size` would corrupt unrelated registers. `sja1105_dynamic_config_poll_valid` treats missing `VALIDENT` as acceptable only for `OP_VALID_ANYWAY` tables, so incorrect access flags can turn successful reads into `-ENOENT`. `SJA1105_MAX_DYN_CMD_SIZE` assumes the largest dynamic payload is `SJA1110_SIZE_GENERAL_PARAMS_DYN_CMD`.

Study notes: the large comment block at top is the architectural key. The dyn ops arrays are the quickest map of what each chip family supports dynamically. `sja1105et_fdb_hash` explains first-generation FDB binning and is consumed by E/T FDB add/delete logic in `sja1105_main.c`.
