# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns/hns_dsaf_gmac.c

Source group: `group-002462-3934f08f2e6c`
Grouped report: `Docs/researches/groups/group-002462-3934f08f2e6c_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns/hns_dsaf_gmac.c`
- Purpose: GMAC backend implementing the `struct mac_driver` callbacks for 1G-class ports via direct register programming.
- Important symbols/config: `g_gmac_stats_string[]` defines the ethtool stats ABI/order; `hns_gmac_init()`, `hns_gmac_enable()/disable()`, and `hns_gmac_adjust_link()` program core MAC state; `hns_gmac_get_regs()` exports a fixed 96-register dump.
- Dependencies/integration: uses `dsaf_read_dev()` / `dsaf_set_dev_*()` register helpers and plugs into the generic MAC layer through `hns_gmac_config()`.
- Risks/study notes: speed programming uses hard-coded register values (`0x6`, `0x7`, `0x8`). Promiscuous handling is limited to debug-port behavior. Stats and register dump counts must stay aligned with `hns_dsaf_gmac.h` and consumer code.
