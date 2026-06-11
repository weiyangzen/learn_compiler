# Research: sources/bpf-next/drivers/net/ethernet/cavium/thunder/Makefile

Source group: `group-002426-c39d5d394b2f`
Grouped report: `Docs/researches/groups/group-002426-c39d5d394b2f_research.md`

## `sources/bpf-next/drivers/net/ethernet/cavium/thunder/Makefile`
- Purpose: build rules for Cavium Thunder NIC drivers.
- Important configuration: `thunder_xcv.o`, `thunder_bgx.o`, `nicpf.o`, and `nicvf.o` are independently gated by `CONFIG_THUNDER_NIC_*`; `nicpf` is built from `nic_main.o`; `nicvf` is built from `nicvf_main.o`, `nicvf_queues.o`, and `nicvf_ethtool.o`.
- Integration role: shows the PF/VF split explicitly and that the visible files here are only part of the Thunder driver stack.
- Risks: no runtime logic here; the main study implication is that many referenced helpers live in files not included in this work item.
- Study notes: use this to separate PF control-plane code (`nic_main.c`) from VF dataplane/ethtool code.
