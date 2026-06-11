# Research: sources/bpf-next/drivers/net/ipa/gsi.h

Source group: `group-002684-a127a9f383eb`
Grouped report: `Docs/researches/groups/group-002684-a127a9f383eb_research.md`

## `sources/bpf-next/drivers/net/ipa/gsi.h`
- Purpose: Public GSI interface and core data structures shared with the rest of the IPA driver.
- Important symbols/configuration: Capacity constants (`GSI_CHANNEL_COUNT_MAX`, `GSI_EVT_RING_COUNT_MAX`, `GSI_TLV_MAX`), ring/transaction/channel/event/GSI structs, channel/event state enums, and exported lifecycle/API functions such as `gsi_init`, `gsi_setup`, `gsi_channel_start/stop/reset`, suspend/resume, and modem flow control.
- Dependencies/integration: Included by IPA-layer code (`ipa.h`, `ipa_cmd.c`, likely endpoint/power logic) and paired with internal-only helpers from `gsi_private.h`; embeds NAPI and network-stack accounting fields directly in `struct gsi_channel`.
- Risks: Structs expose version-sensitive semantics such as “event_bitmap set bits mean unavailable” and TX-only counters embedded in all channels; channel/event array sizes are compile-time caps, while actual hardware support is discovered later and must be respected.
- Study notes: `struct gsi` is the central runtime object; understanding its bitmaps, mutex/completion pair, and embedded arrays makes `gsi.c` much easier to follow.
