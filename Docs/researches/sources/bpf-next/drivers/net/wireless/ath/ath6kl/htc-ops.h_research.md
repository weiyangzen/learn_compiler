# Research: sources/bpf-next/drivers/net/wireless/ath/ath6kl/htc-ops.h

Source group: `group-002750-4ed49cbbe3e3`
Grouped report: `Docs/researches/groups/group-002750-4ed49cbbe3e3_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath6kl/htc-ops.h`
- Purpose: thin inline wrappers around `struct ath6kl_htc_ops`.
- Important symbols/configuration: wrappers for create/start/wait/connect/tx/stop/cleanup, flush helpers, activity updates, RX buffer management, credit setup, and pipe-mode completion callbacks.
- Dependencies: `htc.h` for types and ops signatures, `debug.h` only indirectly through included types.
- Integration role: makes HTC backend selection (`mbox` vs `pipe`) transparent to callers via `ar->htc_ops`.
- Risks: like `hif-ops.h`, assumes a fully populated ops table; missing backend methods would fail at runtime.
- Study notes: useful mainly as a dispatch map showing what the generic core expects HTC implementations to provide.
