# Research: sources/bpf-next/drivers/net/ethernet/amazon/ena/ena_eth_com.c

Source group: `group-002384-a3ecf44b51a7`
Grouped report: `Docs/researches/groups/group-002384-a3ecf44b51a7_research.md`

## `sources/bpf-next/drivers/net/ethernet/amazon/ena/ena_eth_com.c`
- Purpose: ENA fast-path descriptor handling for TX preparation, LLQ bounce-buffer writes, RX completion parsing, and RX descriptor posting.
- Important symbols: `ena_com_prepare_tx()`, `ena_com_rx_pkt()`, `ena_com_add_single_rx_desc()`, `ena_com_cq_empty()`, plus LLQ helpers such as `ena_com_write_bounce_buffer_to_dev()` and `ena_com_create_meta()`.
- Dependencies: `ena_eth_com.h` and, transitively, ENA queue/data structures from `ena_com.h` and ETH descriptor definitions from `ena_eth_io_defs.h`.
- Integration role: operates on already-created IO SQ/CQ objects from `ena_com.c`, filling descriptors in host memory or LLQ device memory and decoding completion descriptors back into driver-owned RX/TX contexts.
- Risks: LLQ mode is sensitive to header sizing, descriptor packing, and burst limits; phase/head/tail management assumes power-of-two queue sizes and exact descriptor accounting; RX packet assembly can fail hard on malformed descriptor sequences (`FIRST` unexpectedly set mid-packet).
- Study notes: study host-memory TX and LLQ TX separately. The control flow around `have_meta`, `sq_update_tail`, and bounce-buffer closing explains how ENA minimizes metadata writes while still supporting inline headers.
