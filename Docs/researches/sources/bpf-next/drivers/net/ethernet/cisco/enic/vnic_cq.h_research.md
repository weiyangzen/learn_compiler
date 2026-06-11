# Research: sources/bpf-next/drivers/net/ethernet/cisco/enic/vnic_cq.h

Source group: `group-002442-17ff89554b52`
Grouped report: `Docs/researches/groups/group-002442-17ff89554b52_research.md`

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/vnic_cq.h`
Purpose: CQ MMIO layout, software CQ state, and inline CQ traversal helpers.
Important symbols/configuration: `struct vnic_cq_ctrl` defines register offsets; `struct vnic_cq` carries ring metadata, color tracking, interrupt offset, and RX adaptive-coalescing counters/timestamps. `vnic_cq_to_clean()` and `vnic_cq_inc_to_clean()` implement software ring walking with color flip on wrap.
Dependencies/integration: used by ENIC RX/TX completion service and by `vnic_cq.c`.
Risks: inline traversal assumes descriptor ring memory is contiguous and correctly sized; corrupted `desc_size`/`desc_count` would break address math.
Study notes: `pkt_size_counter` and coalescing fields show that CQ objects also store runtime RX tuning state, not just descriptor management.
