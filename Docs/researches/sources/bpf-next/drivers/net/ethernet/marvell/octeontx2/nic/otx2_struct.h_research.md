# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/otx2_struct.h

Source group: `group-002542-0d28d597c304`
Grouped report: `Docs/researches/groups/group-002542-0d28d597c304_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/otx2_struct.h`
- Purpose: hardware-facing NIX descriptor/completion ABI for OcteonTX2/CN10K NIC TX/RX paths.
- Important symbols: `enum nix_*` families define CQE/SQE sizes, checksum types, subdescriptor kinds, send-memory algorithms, queue interrupt/status codes; `struct nix_cqe_rx_s`, `nix_cqe_tx_s`, `nix_sqe_hdr_s`, `nix_sqe_ext_s`, `nix_sqe_sg_s`, `nix_sqe_mem_s` are the core wire layouts.
- Dependencies: relies on kernel fixed-width types and `BIT_ULL`; consumed directly by TX/RX, XDP/XSK, QoS, and PTP code.
- Integration role: this header is the common contract between driver software and NIX hardware/FW mailboxes; `otx2_txrx.c` builds SQEs from these layouts and parses CQEs back.
- Risks: C bitfield layout is compiler/endianness sensitive; correctness assumes the kernel/toolchain ABI matches hardware expectations. Reserved fields and descriptor size comments matter because later code walks descriptors by size rather than by higher-level objects.
- Study notes: trace the RX path through `nix_rx_parse_s` and `nix_rx_sg_s`, then the TX path through `nix_sqe_hdr_s` + `EXT`/`SG`/`MEM` subdescriptors.
