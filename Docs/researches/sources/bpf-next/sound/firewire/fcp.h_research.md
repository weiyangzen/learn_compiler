# Research: sources/bpf-next/sound/firewire/fcp.h

Source group: `group-004216-85f3bfa0969a`
Grouped report: `Docs/researches/groups/group-004216-85f3bfa0969a_research.md`

## `sources/bpf-next/sound/firewire/fcp.h`
- Purpose: Public header for the FCP/AV/C helper API.
- Important symbols/configuration: Exposes `AVC_PLUG_INFO_BUF_BYTES`, `enum avc_general_plug_dir`, the three AV/C helpers, `fcp_avc_transaction()`, and `fcp_bus_reset()`.
- Dependencies/integration: Meant for other FireWire ALSA drivers needing AV/C transport without reimplementing response matching.
- Risks: The header itself is thin; callers must understand the response-matching contract of `fcp_avc_transaction()`.
- Study notes: No private state is exposed, only the transaction API surface.
