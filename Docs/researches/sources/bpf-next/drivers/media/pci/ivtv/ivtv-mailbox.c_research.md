# Research: sources/bpf-next/drivers/media/pci/ivtv/ivtv-mailbox.c

Source group: `group-002168-e99dc1ff540f`
Grouped report: `Docs/researches/groups/group-002168-e99dc1ff540f_research.md`

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-mailbox.c`
- Purpose: firmware mailbox transport for encoder, decoder, and OSD commands, including mailbox allocation, command caching, polling, timeout handling, and DMA-mailbox special cases.
- Important symbols: `api_info[]` command metadata table; `ivtv_api_call`, `ivtv_api`, `ivtv_vapi_result`, `ivtv_vapi`, `ivtv_api_get_data`, `ivtv_mailbox_cache_invalidate`.
- Dependencies: low-level MMIO mailbox structs in `ivtv-driver.h`; all higher-level subsystems use this layer for firmware control.
- Integration role: single command gateway from driver logic to cx2341x firmware, with per-command policy flags controlling wait behavior and caching.
- Risks: timeout policy is command-specific and partly heuristic; cache suppression can hide repeated writes for 30 minutes; DMA mailboxes bypass normal result waiting and aggressively clear/recover mailboxes on contention.
- Study notes: `api_info[]` is a high-value reference for understanding which firmware calls are expected to be synchronous, cached, high-volume, or unsafe to block on.
