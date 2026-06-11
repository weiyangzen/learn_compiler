# Research: sources/bpf-next/drivers/net/ethernet/ti/icssm/icssm_prueth.h

Source group: `group-002669-a38e9c1c2673`
Grouped report: `Docs/researches/groups/group-002669-a38e9c1c2673_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/icssm/icssm_prueth.h`
- Shared driver header defining the core software model: firmware modes (`enum pruss_ethtype`), ports/MACs/memory regions, queue metadata, per-port state (`struct prueth_emac`), and device-global state (`struct prueth`).
- Important symbols: `PRUETH_IS_EMAC()` / `PRUETH_IS_SWITCH()` gate many mode-specific paths; `struct prueth_queue_desc` and `struct prueth_queue_info` mirror firmware queue metadata; `struct prueth_private_data` carries SoC-specific firmware names and switch capability.
- Dependencies: pulls in `icssm_switch.h` for queue/memory constants, `icssm_prueth_ptp.h` for PTP offsets, and `icssm_prueth_fdb_tbl.h` for switch FDB types.
- Integration role: ABI bridge between `.c` files in this subset. Most other files consume these types, especially `prueth`, `prueth_emac`, queue descriptors, and firmware mode enums.
- Risks/study notes: `eth_type` is an untyped `unsigned int` inside `struct prueth` rather than an `enum`; queue/descriptor structs are implicitly packed by field layout, so firmware-facing size/alignment assumptions matter.
