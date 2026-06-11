# Research: sources/bpf-next/io_uring/notif.c

Source group: `group-003894-71392226393d`
Grouped report: `Docs/researches/groups/group-003894-71392226393d_research.md`

## `sources/bpf-next/io_uring/notif.c`
Implements zerocopy/send notification requests backed by `ubuf_info`, including completion chaining when multiple SKBs share notification state. Important symbols are `io_alloc_notif`, `io_tx_ubuf_complete`, `io_notif_tw_complete`, `io_link_skb`, and the `io_ubuf_ops` table. It depends on request allocation from the core cache, task_work completion, skb zerocopy hooks, and memory accounting. Integration role is supporting `SEND_ZC`/`SENDMSG_ZC` by creating internal requests whose CQEs report zerocopy completion/usage after the networking stack finishes with user buffers. Risks are around refcounting, chaining multiple notifs onto a common head, same-context assumptions for shared completion, and page-accounting release on completion. Study notes: pair with `net.c` zerocopy paths; notification requests are normal `io_kiocb`s with `IORING_OP_NOP` opcode and special CQE flags.
