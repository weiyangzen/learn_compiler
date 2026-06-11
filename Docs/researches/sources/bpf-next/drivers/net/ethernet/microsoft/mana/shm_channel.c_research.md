# Research: sources/bpf-next/drivers/net/ethernet/microsoft/mana/shm_channel.c

Source group: `group-002598-6d4dbd93ebce`
Grouped report: `Docs/researches/groups/group-002598-6d4dbd93ebce_research.md`

## `sources/bpf-next/drivers/net/ethernet/microsoft/mana/shm_channel.c`
- Purpose: shared-memory control channel between VF and PF for establishing/tearing down the hardware channel controller (HWC).
- Important symbols/configuration: `union smc_proto_hdr` is the visible wire-format control header; `mana_smc_poll_register` waits for ownership handoff via the last shared-memory dword; `mana_smc_setup_hwc` packs four page-frame addresses plus EQ MSI-X vector into a 256-bit message; `mana_smc_teardown_hwc` sends the destroy message and waits for PF acknowledgment.
- Dependencies: uses MMIO accessors, memory/page macros, and the MANA shared-memory constants/types from `<net/mana/gdma.h>` and `<net/mana/shm_channel.h>`.
- Integration role: low-level ABI/tooling-relevant transport code. It encodes physical queue memory locations into the PF/VF handshake protocol and is likely on the earliest initialization/teardown path before higher-level queue traffic exists.
- Risks: protocol is compact and bitfield-heavy, so layout/endianness assumptions are critical. Timeout handling and the special `SHMEM_VF_RESET_STATE` path are central for reset safety. Address packing assumes page alignment and 52-bit PFN encoding.
- Study notes: the most important thing here is the on-wire/shared-memory layout, not Linux netdev logic. Read the comments around packing; they define the effective hardware ABI.
