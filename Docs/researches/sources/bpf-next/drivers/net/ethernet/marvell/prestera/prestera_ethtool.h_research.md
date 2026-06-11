# Research: sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_ethtool.h

Source group: `group-002543-3a4bcb7703a1`
Grouped report: `Docs/researches/groups/group-002543-3a4bcb7703a1_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_ethtool.h`
- Purpose: header exposing the ethtool operations object.
- Important symbols: `extern const struct ethtool_ops prestera_ethtool_ops`.
- Dependencies: includes `<linux/ethtool.h>` and forward-declares Prestera port types.
- Integration role: lets `prestera_main.c` bind the shared ethtool implementation to each netdevice.
- Risks: none in the header itself.
- Study notes: intentionally thin; all behavior lives in `prestera_ethtool.c`.
