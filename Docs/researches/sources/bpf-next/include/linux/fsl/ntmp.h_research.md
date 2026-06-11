# Research: sources/bpf-next/include/linux/fsl/ntmp.h

Source group: `group-003758-9554b61eab0a`
Grouped report: `Docs/researches/groups/group-003758-9554b61eab0a_research.md`

## `sources/bpf-next/include/linux/fsl/ntmp.h`
Purpose: public NTMP/NETC table-management interface for MAC filter and RSS table operations.
Key symbols/config: MAFT key/config structs, CDBR register bundle, table version structs, software ring descriptor structs, `struct ntmp_user`, `struct maft_entry_data`, and APIs `ntmp_init_cbdr()`, `ntmp_maft_*`, `ntmp_rsst_*` gated by `CONFIG_NXP_NETC_LIB`.
Dependencies/integration: NETC control-BD ring management, DMA-backed command rings, device model, and Ethernet address/table programming.
Risks/study notes: stubbed-out disabled-config functions all return success/zero, which can hide missing functionality if callers do not gate by config. Ring ordering is serialized by `ring_lock`.
