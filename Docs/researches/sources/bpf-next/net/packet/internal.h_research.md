# Research: sources/bpf-next/net/packet/internal.h

Source group: `group-004122-11dc7a67c733`
Grouped report: `Docs/researches/groups/group-004122-11dc7a67c733_research.md`

## `sources/bpf-next/net/packet/internal.h`
Purpose: private shared definitions for the packet-socket subsystem.

Important symbols/configuration:
- `struct packet_sock` extends `struct sock` with fanout, RX/TX ring state, bind state, mmap/accounting, timestamp/ring config, cached device, and drop counters.
- `struct packet_ring_buffer` unifies V1/V2 frame rings and V3 block rings via a union of `rx_owner_map` and `prb_bdqc`.
- `struct tpacket_kbdq_core` holds V3 block-queue runtime state, including timer, active block, offsets, and fill lock.
- `struct packet_fanout` and `struct packet_rollover` define multi-socket delivery groups and rollover accounting.
- `packet_sock_flag_set()` / `packet_sock_flag()` manage `PACKET_SOCK_*` feature bits.

Dependencies:
- Relies on kernel socket/net types and `union tpacket_stats_u` / `enum tpacket_versions` from public packet headers.

Integration role:
- Shared contract between `af_packet.c` and `diag.c`; layout stability matters to in-tree consumers, and behavior of many helper macros depends on these exact fields.

Risks:
- `packet_sock` field ordering includes cacheline annotations and first-member `struct sock`; accidental changes can affect performance or correctness.
- The `packet_ring_buffer` union makes version-specific assumptions explicit; misuse across V1/V2/V3 codepaths would be dangerous.

Study notes:
- Start here before reading `af_packet.c`; it names the major moving parts and flags.
