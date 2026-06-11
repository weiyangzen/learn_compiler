# Research: sources/bpf-next/drivers/net/ethernet/ti/icssg/icssg_config.c

Source group: `group-002668-e7aa8f12677e`
Grouped report: `Docs/researches/groups/group-002668-e7aa8f12677e_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/icssg/icssg_config.c`
- Purpose: programs ICSSG runtime state before firmware starts or when link/switch state changes: MII/MIIG registers, queue memories, packet descriptors, VLAN/FDB tables, port-state commands, and firmware management messages.
- Important symbols: `hwq_map` hard-codes per-slice queue numbers and shared-RAM packet-descriptor regions; `icssg_config()` is the main bring-up entry; `icssg_set_port_state()` sends one of `enum icssg_port_state_cmd` via the DRAM `MGR_R30_CMD_OFFSET` mailbox; `icssg_send_fdb_msg()` uses HW queues 56-63/40-41 for command/response exchange.
- Dependencies/config: relies on `regmap` access to `mii_rt`/`miig_rt`, shared RAM/DRAM mappings in `struct prueth`, offsets from `icssg_switch_map.h`, MII/RGMII helpers from `icssg_mii_rt.h`, and queue helpers from `icssg_queues.c`. Buffer layout depends on `pdata.banked_ms_ram` and 64 KiB alignment.
- Integration role: called from `prueth_emac_common_start()` to zero config RAM, initialize queues, set interface mode, write RX flow base IDs, configure MSMC pools for either EMAC or firmware-offload/switch mode, and seed firmware-visible structures. Also provides runtime hooks for FDB/VLAN/PVID operations used by switchdev and multicast handling.
- Risks: heavy firmware ABI coupling through fixed offsets, queue IDs, descriptor sizes, and bitmasks; `icssg_vtbl_modify()` only protects one byte field with a spinlock, so any wider table semantics stay firmware-dependent; `icssg_fdb_lookup()` only scans four returned slots, matching bucket size assumptions; timeouts in `icssg_set_port_state()` and `icssg_send_fdb_msg()` are hard-coded and operationally important.
- Study notes: pay attention to the two MII init paths (`_fw_offload` vs normal) because TX mux polarity flips between modes/slices; IPG programming differs for SR1 and non-SR1; EMAC mode and switch/HSR mode share many primitives but use different buffer-pool population rules.
