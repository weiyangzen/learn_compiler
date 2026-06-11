# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/mcs.h

Source group: `group-002534-f82514dade2a`
Grouped report: `Docs/researches/groups/group-002534-f82514dade2a_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/mcs.h`

- Purpose: shared public header for the MCS subsystem. It defines device IDs, register-related constants, interrupt masks, core driver state, variant ops, resource maps, and the exported AF-facing API surface.
- Important symbols/configuration: `struct mcs` is the central device object with MMIO base, per-direction resource maps, PF/VF interrupt masks, cached `tx_sa_active`, and a variant `mcs_ops` table. `struct hwinfo` carries hardware shape (`tcam_entries`, `secy_entries`, `sc_entries`, `sa_entries`, `lmac_cnt`, `mcs_blks`, `ip_vec`). `struct mcs_rsrc_map` ties ownership maps to `rsrc_bmap` allocators. Control-packet rule space is partitioned by `MCS_CTRLPKT_*_OFFSET` and `MCS_MAX_CTRLPKT_RULES`.
- Dependencies: pulls in `linux/bits.h` and `rvu.h`; many declared request/response structs and enums come from other AF mailbox headers not shown here. Inline `mcs_reg_read()`/`mcs_reg_write()` assume MMIO access through `readq()/writeq()`.
- Integration role: shared contract between the core driver, CN10K-B/CNF10K-B variant files, and the RVU mailbox bridge. The ops table is the main abstraction boundary for per-silicon differences.
- Risks: several APIs are declared generically (`mcs_tx_sa_mem_map_write`, `mcs_flowid_secy_map`, etc.) even though visible code mostly calls the variant hooks directly through `mcs_ops`; readers should track the actual call path. Raw MMIO helpers provide no validation or locking, so call sites must enforce ordering and serialization.
- Study notes: this header captures most of the driver’s conceptual model: one MCS device contains separate RX/TX resource namespaces, but shared PF/VF notification state and a single hardware-capabilities descriptor.
