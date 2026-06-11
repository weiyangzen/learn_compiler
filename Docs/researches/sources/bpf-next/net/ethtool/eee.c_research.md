# Research: sources/bpf-next/net/ethtool/eee.c

Source group: `group-004058-c9317713ae99`
Grouped report: `Docs/researches/groups/group-004058-c9317713ae99_research.md`

## `sources/bpf-next/net/ethtool/eee.c`
Purpose: netlink GET/SET handler for Energy Efficient Ethernet state and advertised EEE link modes. Important symbols: `eee_prepare_data()`, `eee_reply_size()`, `eee_fill_reply()`, `ethnl_set_eee()`, and `ethnl_eee_request_ops`. Dependencies/integration: uses `struct ethtool_keee`, driver `get_eee`/`set_eee`, and bitset helpers over the global `link_mode_names` table. Risks/study notes: the setter updates `advertised`, `eee_enabled`, `tx_lpi_enabled`, and `tx_lpi_timer` but does not locally validate requested advertised modes against supported modes; that enforcement is left to the driver.
