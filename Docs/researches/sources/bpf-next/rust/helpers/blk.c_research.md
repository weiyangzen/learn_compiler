# Research: sources/bpf-next/rust/helpers/blk.c

Source group: `group-004161-499f9bde8fc7`
Grouped report: `Docs/researches/groups/group-004161-499f9bde8fc7_research.md`

## `sources/bpf-next/rust/helpers/blk.c`
Purpose: Exposes blk-mq request/PDU conversions to Rust.

Important symbols/configuration: `rust_helper_blk_mq_rq_to_pdu`, `rust_helper_blk_mq_rq_from_pdu`.

Dependencies/integration: Wraps `blk_mq_rq_to_pdu` / `blk_mq_rq_from_pdu`.

Risks: PDU typing is inherently unsafe; Rust side must know the exact embedded request-private layout.

Study notes: These helpers are ABI-sensitive because they bridge raw pointer arithmetic hidden in C macros.
