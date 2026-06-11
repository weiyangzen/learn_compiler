# Research: sources/bpf-next/drivers/net/ethernet/intel/igc/igc_ethtool.c

Source group: `group-002516-4187c1a56e67`
Grouped report: `Docs/researches/groups/group-002516-4187c1a56e67_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/igc/igc_ethtool.c`
- Purpose: main ethtool control plane for the driver: stats, self-tests, EEPROM access, ring sizing, coalescing, RSS, ntuple filters, channels, EEE, MAC Merge/MM, timestamping, link settings, WoL, and private flags.
- Important symbols/configuration: `igc_gstrings_stats[]` and `igc_gstrings_net_stats[]` define exported stat names/offsets; `igc_ethtool_ops` registers the full ethtool callback table; `IGC_PRIV_FLAGS_*` expose `legacy-rx` and `reverse-tsn-txq-prio`; RSS and ntuple paths manipulate `IGC_MRQC`, `adapter->rss_indir_tbl`, and `adapter->nfc_rule_list`.
- Dependencies: broad dependency hub over core driver state (`struct igc_adapter`, `struct igc_hw`, ring resources, stats locks), Linux ethtool APIs, PM, MDIO, TSN/MM helpers, NVM ops, PHY ops, PTP clock support, and diagnostic helpers from `igc_diag.c`.
- Integration role: this is the user-kernel management surface for the NIC. Most externally visible runtime reconfiguration flows enter here and fan out into reset/reinit, MMIO writes, queue resource rebuilds, or rule programming.
- Risks/study notes: `igc_ethtool_get_regs()` contains a known ABI-preserving indexing bug where `RAL/RAH` entries are overwritten by later register blocks and then duplicated later; consumers must use the preserved duplicate slots if they care. Ring resizing carefully avoids changing ring object addresses because MSI-X handlers hold pointers. NFC rule logic supports only a constrained subset of Ethernet-flow matching; validation is split between ethtool parsing and lower-level add/del helpers. Many setters perform live resets/reinits and depend on `__IGC_RESETTING` serialization.
