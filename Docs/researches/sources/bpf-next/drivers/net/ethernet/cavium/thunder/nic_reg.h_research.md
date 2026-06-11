# Research: sources/bpf-next/drivers/net/ethernet/cavium/thunder/nic_reg.h

Source group: `group-002426-c39d5d394b2f`
Grouped report: `Docs/researches/groups/group-002426-c39d5d394b2f_research.md`

## `sources/bpf-next/drivers/net/ethernet/cavium/thunder/nic_reg.h`
- Purpose: register map and low-level bitfield layout definitions for Thunder NIC PF/VF hardware.
- Important content: PF and VF CSR offsets, mailbox offsets, queue register blocks, interrupt-vector register bases, parser/tunnel constants, and `struct pkind_cfg` bitfield layout.
- ABI/config role: this file is the hardware/software contract for register programming used by both PF and VF code. Constants like `NIC_Q_NUM_SHIFT`, `NIC_QS_ID_SHIFT`, and `NIC_VF_NUM_SHIFT` are central to address composition.
- Dependencies/integration: used extensively by `nic_main.c` and VF-side queue/ethtool code; tunnel-related constants drive VXLAN/Geneve parsing enablement in PF code.
- Risks: register map errors are catastrophic; many offsets are sparse/high absolute values. `struct pkind_cfg` depends on endianness macros and exact bitfield packing.
- Study notes: treat this as reference material while reading PF/VF code rather than a standalone logic file.
