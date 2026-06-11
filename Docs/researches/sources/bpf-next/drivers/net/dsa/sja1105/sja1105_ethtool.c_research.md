# Research: sources/bpf-next/drivers/net/dsa/sja1105/sja1105_ethtool.c

Source group: `group-002376-735ff7cf043f`
Grouped report: `Docs/researches/groups/group-002376-735ff7cf043f_research.md`

## `sources/bpf-next/drivers/net/dsa/sja1105/sja1105_ethtool.c`
Purpose: exposes per-port hardware counters through ethtool stats APIs.

Important symbols/configuration: `enum sja1105_counter_index` enumerates all counters, split between common E/T counters and extra P/Q/R/S ETHER counters; `struct sja1105_port_counter` stores area, name, register offset, bit range, and 64-bit-ness; `sja1105_port_counters[]` is the static register map; public hooks are `sja1105_get_ethtool_stats`, `sja1105_get_strings`, and `sja1105_get_sset_count`.

Dependencies: uses `priv->info->regs->stats[...]` register bases from chip info, `sja1105_xfer_buf` for SPI reads, `sja1105_unpack` for field extraction, and DSA/ethtool helpers.

Integration role: wired into `dsa_switch_ops` in `sja1105_main.c` to provide userspace visibility into MAC, HL1/HL2, and ETHER diagnostics.

Risks: the counter table is the ABI here; wrong offsets or bit ranges silently misreport stats. Device-family branching is coarse (`E/T` vs “others”), so the enum/table ordering must preserve the `__MAX_*` split. Failed reads stop population mid-stream and log once.

Study notes: `is_64bit` controls 8-byte SPI reads; otherwise fields are extracted from 4-byte registers. The name array being empty is used as a skip marker.
