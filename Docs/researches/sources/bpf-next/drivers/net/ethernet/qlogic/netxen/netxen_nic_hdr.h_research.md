# Research: sources/bpf-next/drivers/net/ethernet/qlogic/netxen/netxen_nic_hdr.h

Source group: `group-002612-ae69d9cceeb1`
Grouped report: `Docs/researches/groups/group-002612-ae69d9cceeb1_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/netxen/netxen_nic_hdr.h`
- Purpose: low-level hardware register/address map header for NetXen ASICs, including CRB hub/agent addressing, MMIO windows, NIC/NIU registers, PCIe semaphore/interrupt registers, flash opcodes, and link-state helpers.
- Important symbols: `NETXEN_NIC_REG`, `NETXEN_NIC_REG_2`, `NX_CDRP_*_OFFSET`, CRB window macros, NIU/XGE register definitions, link-state macros, semaphore register macros, and `NX_LEGACY_INTR_CONFIG`.
- Dependencies: kernel integer types only; consumed by all NetXen sources that touch hardware.
- Integration role: hardware ABI layer beneath `netxen_nic.h`. Context setup, ethtool register dumps, PHY/link handling, and firmware command plumbing all depend on these exact offsets and windowing rules.
- Risks: pure macro arithmetic with many function/port-indexed expressions; callers can silently hit wrong MMIO regions if they choose the wrong window or revision path. This file encodes hardware contracts directly rather than discovering them dynamically.
- Study notes: it mixes ASIC topology, register rebasing, flash commands, and interrupt routing in one place. Reading it alongside `netxen_nic_ctx.c` makes the legacy-vs-firmware-managed context split much easier to follow.
