# Research: sources/bpf-next/drivers/net/ethernet/microchip/vcap/vcap_api_debugfs.c

Source group: `group-002596-b550f79cd70d`
Grouped report: `Docs/researches/groups/group-002596-b550f79cd70d_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/vcap/vcap_api_debugfs.c`
- Purpose: debugfs/seqfile presentation layer for VCAP instances, per-port info, decoded rules, and raw address scans.
- Important symbols: `vcap_debugfs_show_rule_keyfield()` and `vcap_debugfs_show_rule_actionfield()` format typed values with field-width awareness; `vcap_show_admin()` decodes each stored rule into a temporary software copy before printing; `vcap_show_admin_raw()` walks addresses and reports possible rule starts/keysets without full decode.
- Dependencies: uses private internals from `vcap_api_private.h`, public debugfs declarations, `seq_file` helpers, and the same control/model metadata used by the encoder. It depends on `vcap_decode_rule()` to reconstruct client-friendly fields from cache streams.
- Integration role: operator tooling. It is the human-readable inspection path for rule placement, field values, action values, and instance geometry, and delegates per-port status rendering to the platform `port_info` callback.
- Risks: formatting paths contain special-case logic that must mirror encoding/endianness behavior, especially IPv6 and w32be-packed values; `vcap_debugfs_show_rule_actionfield()` computes `fmsk = (1 << width) - 1` for `U32` actions without a visible width-32 guard, so full-width action fields are a likely overflow edge; raw scanning reports based on the first matching keyset and may not explain ambiguities.
- Study notes: IPv4 uses `%pI4h`, MAC uses `%pMR`, and IPv6 first passes through `vcap_netbytes_copy()` because stored byte order is not normal network order; disabled rules use `vcap_rule_get_keysets()` instead of stream inspection because their authoritative copy is in software lists.
