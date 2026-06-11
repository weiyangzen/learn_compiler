# Research: sources/bpf-next/drivers/net/ethernet/ti/icssm/icssm_switch.h

Source group: `group-002669-a38e9c1c2673`
Grouped report: `Docs/researches/groups/group-002669-a38e9c1c2673_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/icssm/icssm_switch.h`
- Central firmware ABI/map header for ICSSM queueing, buffer descriptors, shared SRAM/DRAM/OCMC offsets, queue sizes, and switch/FDB layout.
- Important symbols: descriptor bit masks like `PRUETH_BD_*`, queue geometry (`QUEUE_*_SIZE`, `HOST_QUEUE_*_SIZE`, `NUM_QUEUES`), and the large family of `P0_/P1_/P2_...` offset macros that all runtime code uses.
- Dependencies: this file is mostly standalone but its FDB size macros reference struct sizes declared elsewhere.
- Integration role: every ICSSM data-path file depends on these constants to talk to PRU firmware correctly. `icssm_prueth.c` parses packet descriptors with these masks; switch code maps FDB regions with the FDB offsets.
- Risks/study notes: this is the highest ABI-sensitivity file in the subset. The comment explicitly says memory parameters must not change without firmware changes; descriptor bit semantics and offset math are the contract.
