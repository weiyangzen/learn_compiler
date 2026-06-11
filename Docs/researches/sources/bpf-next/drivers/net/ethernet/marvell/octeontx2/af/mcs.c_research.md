# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/mcs.c

Source group: `group-002534-f82514dade2a`
Grouped report: `Docs/researches/groups/group-002534-f82514dade2a_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/mcs.c`

- Purpose: primary Marvell MCS PCI driver implementation. It owns MMIO programming, statistics read/clear paths, resource bookkeeping, control-packet rule programming, interrupt dispatch, per-port setup, global init, and PCI probe/remove.
- Important symbols/configuration: `mcs_get_*_stats()` families map hardware counters into software structs; `mcs_clear_stats()`/`mcs_clear_all_stats()` use `MCSX_CSE_{RX,TX}_SLAVE_CTRL` to trigger read-to-clear behavior; `mcs_alloc_*`/`mcs_free_*` manage `flow_ids`, `secy`, `sc`, `sa`, and control-packet rules via `rvu_alloc_rsrc()`/`rvu_free_rsrc()` bitmaps; `mcs_install_flowid_bypass_entry()` reserves the last TCAM/SecY entries as a default bypass path; `mcs_register_interrupts()` enables MSI-X plus CPM/BBE/PAB interrupt masks; `mcs_probe()` selects either `cn10kb_mcs_ops` or `cnf10kb_get_mac_ops()` based on `subsystem_device`.
- Dependencies: Linux PCI/IRQ/device APIs, `mcs.h` types, `mcs_reg.h` register-offset macros, and RVU bitmap allocators from `rvu.h`. Variant behavior is pushed through `mcs->mcs_ops` and `mcs->hw->mcs_blks`.
- Integration role: this is the hardware-facing half of the AF MCS subsystem. `mcs_rvu_if.c` calls these helpers to service mailbox requests from PFs/VFs; `mcs_cnf10kb.c` supplies the CNF10K-B-specific register layout/interrupt behavior.
- Risks: `mcs_ena_dis_flowid_entry()` and `mcs_ena_dis_sc_cam_entry()` select bank 1 for IDs `> 63` but still use `BIT_ULL(flow_id/sc_id)`, which is incorrect/undefined for IDs 64+ instead of rebasing to the bank-local bit index. `mcs_alloc_all_rsrc()` does no rollback on intermediate failure, so partially allocated resources can leak. `mcs_remove()` never `list_del()`s the device from `mcs_list`, leaving stale global-list state after removal. Several loops use `map->secy.max` while operating on SC state; that is only safe because current visible hardware tables size `secy_entries == sc_entries`.
- Study notes: the file is organized around hardware object types: FlowID TCAM, SecY, SC, SA, plus sideband interrupt blocks. Many register writes are bit-packed manually rather than via named bitfields, so cross-check against `mcs_reg.h` offsets when tracing behavior.
