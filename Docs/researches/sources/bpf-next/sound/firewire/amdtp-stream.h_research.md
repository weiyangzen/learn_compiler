# Research: sources/bpf-next/sound/firewire/amdtp-stream.h

Source group: `group-004215-012c50a8b335`
Grouped report: `Docs/researches/groups/group-004215-012c50a8b335_research.md`

## `sources/bpf-next/sound/firewire/amdtp-stream.h`
Purpose: core AMDTP stream/domain ABI for FireWire audio drivers; defines packet descriptors, stream state, rate/SYT metadata, and domain-level synchronization/wait helpers.

Important symbols/configuration: `enum cip_flags` encodes device/protocol quirks, `enum cip_sfc` maps nominal rates, `struct amdtp_stream` carries FW isoch context, PCM state, backend callback, and per-direction TX/RX context unions, and `struct amdtp_domain` coordinates multi-stream start/PCM pointering. Dependencies/integration: used by protocol backends such as AM824/DOT plus BeBoB/DICE drivers; depends on ALSA PCM, FireWire iso contexts, and `packets-buffer.h`. Risks/study notes: many flags are hardware-quirk gates and semantically subtle (`DBC`, `SYT`, header absence, replay); correctness depends on matching direction-specific state and `amdtp_domain_wait_ready()` timing.
