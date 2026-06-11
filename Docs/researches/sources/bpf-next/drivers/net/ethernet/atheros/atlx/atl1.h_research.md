# Research: sources/bpf-next/drivers/net/ethernet/atheros/atlx/atl1.h

Source group: `group-002397-b6a868f6a643`
Grouped report: `Docs/researches/groups/group-002397-b6a868f6a643_research.md`

## `sources/bpf-next/drivers/net/ethernet/atheros/atlx/atl1.h`
- Purpose: `atl1`-specific hardware/driver definitions layered on top of shared `atlx.h`.
- Important symbols/configuration:
  - Driver aliasing macros map shared `atlx_*` helpers to `atl1` implementations, e.g. `atlx_check_link`, `atlx_hash_mc_addr`, `atlx_set_mac`.
  - Register/bitfield definitions for `atl1`-specific queue, descriptor, mailbox, interrupt, flow-control, CMB/SMB, and WOL programming.
  - Descriptor/message structures: `stats_msg_block`, `coals_msg_block`, `rx_return_desc`, `rx_free_desc`, `tx_packet_desc`.
  - Ring/container types: `atl1_ring_header`, `atl1_buffer`, `atl1_tpd_ring`, `atl1_rfd_ring`, `atl1_rrd_ring`, `atl1_smb`, `atl1_cmb`.
  - Main state objects: `struct atl1_hw`, `struct atl1_adapter`, `struct atl1_sft_stats`.
- Dependencies:
  - Includes standard kernel net/driver headers plus `atlx.h` for shared definitions not shown here.
  - Function prototypes are `static`, matching same-TU use from `atl1.c`.
- Integration role:
  - Defines the binary layout of all host-side DMA descriptors and status blocks consumed by `atl1.c`.
  - Encodes queue sizes, TX offload bit layouts, mailbox indices, and adapter state shared across lifecycle/datapath code.
- Risks:
  - Descriptor bitfield comments are dense but necessary; offload correctness depends on exact `TPD_*` encodings.
  - Shared alias macros can obscure where logic actually lives when navigating between `atl1.c`, `atlx.h`, and included `atlx.c`.
  - `ATL1_REG_COUNT` and the register-dump logic rely on this register map staying accurate.
- Study notes:
  - This header is the best place to understand the `atl1` DMA model before reading the `.c` file.
  - `rx_return_desc` and `tx_packet_desc` define almost all RX/TX hot-path parsing/formatting behavior.
  - The adapter struct shows concurrency domains clearly: `lock`, `mb_lock`, NAPI, timer, work items, and coherent DMA blocks.
