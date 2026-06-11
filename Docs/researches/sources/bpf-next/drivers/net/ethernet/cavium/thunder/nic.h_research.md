# Research: sources/bpf-next/drivers/net/ethernet/cavium/thunder/nic.h

Source group: `group-002426-c39d5d394b2f`
Grouped report: `Docs/researches/groups/group-002426-c39d5d394b2f_research.md`

## `sources/bpf-next/drivers/net/ethernet/cavium/thunder/nic.h`
- Purpose: central Thunder NIC shared header for PF/VF constants, interrupt layout, RSS/PFC/stats structs, VF mailbox ABI, and `struct nicvf`.
- Important symbols: `struct nicvf` is the VF runtime state with queue sets, XDP/PTP/RSS/PFC/link/interrupt/statistics fields; mailbox ABI is defined by `union nic_mbx` plus message structs like `nic_cfg_msg`, `qs_cfg_msg`, `rss_cfg_msg`, `bgx_link_status`, `pfc`, and `xcast`.
- Configuration/ABI: hardcodes PCI device/subsystem IDs, VF counts, interrupt vector layouts, queue limits, RSS key/table sizing, mailbox opcodes, and many stats enums. `NIC_PF_VF_MAILBOX_SIZE` is 2 64-bit words, so the PF/VF mailbox ABI is strictly 128 bits.
- Dependencies/integration: shared by PF (`nic_main.c`) and VF files; depends on `thunder_bgx.h`, queue definitions from unseen headers, Linux network/PCI/interrupt APIs, and optional PTP support.
- Risks: the mailbox ABI relies on packed C struct layout inside `union nic_mbx`; compatibility depends on both PF and VF using the same layout and endianness assumptions. `struct nicvf` is large and stateful, with many asynchronous paths (tasklets, delayed work, workqueues, mailbox flags) visible even in the declaration.
- Study notes: for PF/VF coordination, the mailbox message definitions in this header are the key contract.
