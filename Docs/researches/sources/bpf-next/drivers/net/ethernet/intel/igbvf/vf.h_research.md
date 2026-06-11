# Research: sources/bpf-next/drivers/net/ethernet/intel/igbvf/vf.h

Source group: `group-002515-f4fa8c11772b`
Grouped report: `Docs/researches/groups/group-002515-f4fa8c11772b_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/igbvf/vf.h`
- Purpose: VF hardware model header. It defines device IDs, descriptor formats, hardware op tables, MAC/MBX info structures, stats structures, and the `struct e1000_hw` representation used by the VF driver.
- Important symbols/config: `union e1000_adv_{rx,tx}_desc`, `struct e1000_adv_tx_context_desc`, `enum e1000_mac_type`, `struct e1000_mac_operations`, `struct e1000_mbx_operations`, `struct e1000_hw`, and hardware capability constants like `E1000_RAR_ENTRIES_VF`.
- Dependencies/integration role: shared contract for `netdev.c`, `vf.c`, `mbx.c`, and `regs.h`; it abstracts PF-mediated operations behind function pointers.
- Risks/study notes: descriptor layout definitions are ABI-critical for DMA ring access; mailbox lock lives inside `struct e1000_hw`, so code treats hardware control operations as synchronized around that object.
