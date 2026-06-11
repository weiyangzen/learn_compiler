# Research: sources/bpf-next/net/hsr/hsr_device.c

Source group: `group-004060-7570dae8172b`
Grouped report: `Docs/researches/groups/group-004060-7570dae8172b_research.md`

## `sources/bpf-next/net/hsr/hsr_device.c`
- Purpose: netdevice implementation for virtual HSR/PRP masters, including setup, MTU/features, timers, supervision-frame generation, VLAN propagation, and final topology assembly.
- Important symbols: `hsr_dev_setup()`, `hsr_dev_finalize()`, `hsr_dev_xmit()`, `hsr_check_carrier_and_operstate()`, supervision senders `send_hsr_supervision_frame()` / `send_prp_supervision_frame()`, and `hsr_device_ops`.
- Dependencies/integration: uses port management helpers, forwarding logic, frame-registry helpers, timers for announce/prune, debugfs setup, and protocol-operation tables `hsr_ops` / `prp_ops`.
- Risks/study notes: finalize order matters: create self node, register master, then attach slaves/interlink, then arm timers. PRP version mutates slave B MAC to slave A’s MAC. MTU is constrained by the smallest slave minus tag size. RedBox mode adds interlink handling and proxy announce/prune timers.
