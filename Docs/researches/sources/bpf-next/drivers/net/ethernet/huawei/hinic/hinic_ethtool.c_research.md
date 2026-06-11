# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_ethtool.c

Source group: `group-002468-6934cd746404`
Grouped report: `Docs/researches/groups/group-002468-6934cd746404_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_ethtool.c`
- Large ethtool implementation for PF/VF HiNIC netdevices covering link settings, ring depth, interrupt coalescing, pause frames, channel counts, RSS hash/indir/field selection, stats strings/data, loopback self-tests, LED identify, and module EEPROM/info.
- Important symbols include `hinic_get/set_link_ksettings()`, `hinic_get/set_ringparam()`, `hinic_get/set_coalesce()`, RSS helpers (`hinic_get/set_rxfh*`, `hinic_get/set_rxfh_fields()`), stats tables, loopback routines `hinic_run_lp_test()/do_lp_test()`, and the PF/VF-specific `ethtool_ops` tables.
- Dependencies are broad: port/mgmt/hardware APIs, queue stats, netdev open/close, EEPROM/SFP helpers, and local `hinic_dev` configuration caches; this file is the main user-facing control/diagnostic surface.
- Risks include restart-heavy mutations (`set_ringparam`, `set_channels`), mixed PF/VF capability paths, unit conversions for coalescing, and RSS state cached both in software and firmware; loopback self-test temporarily disrupts carrier/tx and depends on RX test-buffer correctness.
- Study note: separate “cached software preference” paths from “live hardware query/set” paths; many setters update local caches only after firmware success.
