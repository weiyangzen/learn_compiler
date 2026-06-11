# Research: sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2x00debug.c

Source group: `group-002851-ef5272f6c5c8`
Grouped report: `Docs/researches/groups/group-002851-ef5272f6c5c8_research.md`

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2x00debug.c`
- Purpose: debugfs support for live register access, queue stats, crypto stats, and frame dumping to userspace.
- Important symbols: `struct rt2x00debug_intf`, `rt2x00debug_dump_frame`, `rt2x00debug_update_crypto`, queue-dump read/poll/open/release handlers, generated register read/write file ops via `RT2X00DEBUGFS_OPS`, and register/debugfs tree creation in `rt2x00debug_register`.
- Dependencies: debugfs, skb queues, user-copy APIs, `rt2x00dump_hdr`, per-driver `struct rt2x00debug`, and optional crypto capability.
- Integration role: optional instrumentation layer attached during probe and removed on teardown/suspend; exposes both binary frame capture and low-level register poking.
- Risks: queue dump is single-reader only and can drop frames when the internal skb queue exceeds 20 entries. Register write paths accept user-provided values directly into backend debug hooks, so misuse can destabilize hardware.
- Study notes: the frame dump format is `[rt2x00dump_hdr][descriptor][frame]`; `SKBDESC_DESC_IN_SKB` controls whether the descriptor is copied separately.
