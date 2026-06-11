# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns/hns_dsaf_main.c

Source group: `group-002462-3934f08f2e6c`
Grouped report: `Docs/researches/groups/group-002462-3934f08f2e6c_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns/hns_dsaf_main.c`
- Purpose: main DSAF platform driver. It parses device config, initializes hardware blocks, manages soft TCAM mirrors, exposes MAC table operations, and wires together DSAF, MAC, PPE, and AE initialization.
- Important symbols/config: `hns_dsaf_get_cfg()` reads `mode`, `desc-num`, `buf-size`, reset offsets, and memory resources; `hns_dsaf_init_hw()` sequences reset, common config, inode/SBM/TBL/VOQ init; `hns_dsaf_set_mac_uc_entry()`, `hns_dsaf_add_mac_mc_port()`, and related delete helpers implement the software-managed TCAM API.
- Dependencies/integration: central integration point for `hns_dsaf_misc`, `hns_dsaf_mac`, `hns_dsaf_ppe`, `hns_dsaf_rcb`, and the AE adapter.
- Risks/study notes: this file contains most hardware policy and many magic thresholds/register layouts. Soft TCAM state in `soft_mac_tbl` must remain synchronized with hardware updates under `tcam_lock`. Promiscuous mode on v2 uses reserved fuzzy TCAM entries near the end of the table.
