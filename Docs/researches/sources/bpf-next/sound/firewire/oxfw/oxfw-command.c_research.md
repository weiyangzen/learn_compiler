# Research: sources/bpf-next/sound/firewire/oxfw/oxfw-command.c

Source group: `group-004217-80e9bb9ff7fd`
Grouped report: `Docs/researches/groups/group-004217-80e9bb9ff7fd_research.md`

## `sources/bpf-next/sound/firewire/oxfw/oxfw-command.c`
- Purpose: Encodes AV/C commands for stream format set/get and general signal-format inquiry on OXFW devices.
- Important symbols: `avc_stream_set_format()`, `avc_stream_get_format()`, `avc_general_inquiry_sig_fmt()`; command buffers are manually assembled and validated against echoed fields in `fcp_avc_transaction()`.
- Dependencies: FireWire AV/C transport helper `fcp_avc_transaction()`, AM824/CIP rate tables from included headers.
- Integration role: Control-plane backend for `oxfw-stream.c` discovery and reconfiguration.
- Risks: Manual buffer construction is brittle; error mapping treats short responses and unexpected status bytes as transport/config errors; callers must size response buffers correctly.
- Study notes: `get_format()` normalizes replies by stripping protocol header bytes so callers see only stream-format payloads.
