# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/mcs_cnf10kb.c

Source group: `group-002534-f82514dade2a`
Grouped report: `Docs/researches/groups/group-002534-f82514dade2a_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/mcs_cnf10kb.c`

- Purpose: CNF10K-B-specific MCS implementation details. It supplies the `mcs_ops` instance, hardware-capability sizing, parser/custom-tag configuration, SA/SecY mapping formats, force-clock sequencing for stats, and CNF-specific interrupt event translation.
- Important symbols/configuration: `cnf10kb_mcs_set_hw_capabilities()` sets a 7-block, 4-LMAC-per-block layout with 64 TCAM/SecY/SC entries and 128 SAs. `cnf10kb_mcs_parser_cfg()` programs custom-tag registers for VLAN C-tag/S-tag and enables custom etypes plus SecTAG recognition. `cnf10kb_mcs_flowid_secy_map()` differs from CN10K-B TX layout by writing `sci` to `SECY_MAP_MEM_0` and policy bits to `MEM_1`. `mcs_set_force_clk_en()` gates accurate stats collection by toggling `MCSX_MIL_GLOBAL[4]` and polling `MCSX_MIL_IP_GBL_STATUS`.
- Dependencies: relies on `mcs.h`, `mcs_reg.h`, and the common interrupt queue helper `mcs_add_intr_wq_entry()`.
- Integration role: selected from `mcs_probe()` for non-`PCI_SUBSYS_DEVID_CN10K_B` devices. The common file delegates parser setup, mapping writes, and BBE/PAB interrupt handling through this ops table.
- Risks: `mcs_set_force_clk_en()` logs timeout but always returns `0`, so callers cannot distinguish success from stale-stat conditions. `cnf10kb_mcs_bbe_intr_handler()` decides FIFO type from `if (intr & 0xFULL)` inside the per-bit loop; mixed lower/upper-nibble interrupt cases will classify every queued event the same way. TX PN-threshold/wrap handlers depend on software-maintained `mcs->tx_sa_active[]` staying synchronized with mailbox writes.
- Study notes: the main silicon differences versus `mcs.c`’s CN10K-B helpers are narrower field widths (`0x3F`/`0x7F` masks), explicit auto-rekey registers, and the need to force clocks on before reading statistics.
