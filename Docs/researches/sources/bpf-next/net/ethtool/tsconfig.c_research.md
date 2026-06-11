# Research: sources/bpf-next/net/ethtool/tsconfig.c

Source group: `group-004060-7570dae8172b`
Grouped report: `Docs/researches/groups/group-004060-7570dae8172b_research.md`

## `sources/bpf-next/net/ethtool/tsconfig.c`
- Purpose: exposes current hardware timestamp configuration and allows userspace to switch timestamp provider and active hwtstamp settings.
- Important symbols: `tsconfig_prepare_data()`, `tsconfig_fill_reply()`, `ethnl_set_tsconfig()`, `tsconfig_set_hwprov_from_desc()`, `ethnl_tsconfig_request_ops`.
- Dependencies/integration: depends on `ndo_hwtstamp_get/set`, phylib-aware wrappers `dev_get_hwtstamp_phylib()` / `dev_set_hwtstamp_phylib()`, provider resolution helpers, and bitset encoding for tx types / rx filters / flags.
- Risks/study notes: provider switch and config change are separated; changing provider first disables the existing source with a zero config before replacing `dev->hwprov`. TX type and RX filter requests must resolve to exactly one bit. If post-set readback fails, the code reports an extack but still treats the set as successful unless the error is not `-EOPNOTSUPP`.
