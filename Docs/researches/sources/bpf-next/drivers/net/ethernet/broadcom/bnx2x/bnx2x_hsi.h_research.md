# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnx2x/bnx2x_hsi.h

Source group: `group-002406-2a493abd0b81`
Grouped report: `Docs/researches/groups/group-002406-2a493abd0b81_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnx2x/bnx2x_hsi.h`
Purpose: the main hardware/software interface header for the driver. It defines NVRAM/shared-memory layouts, mailbox protocols, DCBX/LLDP formats, interrupt/status-block formats, DMAE/doorbell descriptors, Ethernet slow/fast-path structures, event ring elements, congestion-management structs, and statistics blocks.

Important symbols/configuration: key top-level regions are `shared_hw_cfg`, `port_hw_cfg`, `shared_feat_cfg`, `port_feat_cfg`, `shmem_region`, `shmem2_region`, and `mf_cfg`; these describe persistent board config plus live MCP/driver shared memory. Mailbox interaction centers on `drv_port_mb` and `drv_func_mb` with large `DRV_MSG_CODE_*` / `FW_MSG_CODE_*` enums. Datapath ABI is defined by structures like `eth_context`, `eth_tx_*` BDs, `eth_rx_cqe`, `eth_spe`, `client_init_ramrod_data`, `function_start_data`, `event_ring_msg`, `hc_*status_block*`, and `dmae_command`. Endianness is handled explicitly throughout with `#ifdef __BIG_ENDIAN` / `__LITTLE_ENDIAN`, and many fields are `__le16/__le32`.

Dependencies: includes `bnx2x_fw_defs.h` and `bnx2x_mfw_req.h`. Also depends on many external constants/macros such as `PORT_MAX`, `NVM_PATH_MAX`, `PAGE_SIZE`, and standard kernel endian types. Several structures reference limits/constants declared in `bnx2x_fw_defs.h`.

Integration role: this is the central ABI contract between host driver, bootcode/MFW, and storm firmware. Runtime code, NVRAM parsing, shared-memory synchronization, slow-path command submission, queue setup, statistics collection, and VF/PF coordination all derive their binary layout from this file.

Risks: highest-risk file in the set. Layout is highly packed and field-order-sensitive; endian branches must match firmware expectations exactly. Many comments describe implicit contracts rather than enforced invariants. There are also legacy-generation branches and “should not be accessed” notes that require careful chip gating. Duplicate/near-duplicate flag names and dense bitfields make misuse easy.

Study notes: do not read linearly. Break it into domains: NVRAM/shared config, mailboxes/shared memory, DCBX/LLDP, queue/descriptor ABI, event/status blocks, and statistics. Cross-reference constants from `bnx2x_fw_defs.h` while studying queue and storm-memory structures.
