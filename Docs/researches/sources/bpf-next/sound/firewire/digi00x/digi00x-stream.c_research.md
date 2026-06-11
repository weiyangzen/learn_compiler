# Research: sources/bpf-next/sound/firewire/digi00x/digi00x-stream.c

Source group: `group-004216-85f3bfa0969a`
Grouped report: `Docs/researches/groups/group-004216-85f3bfa0969a_research.md`

## `sources/bpf-next/sound/firewire/digi00x/digi00x-stream.c`
- Purpose: Core duplex streaming/resource manager for Digi 002/003. It owns rate/clock register I/O, isochronous resource allocation, session start/stop, and kernel/user stream locking.
- Important symbols/configuration: `snd_dg00x_stream_rates[]` and `snd_dg00x_stream_pcm_channels[]` encode supported rates and per-rate PCM channel counts. `READY_TIMEOUT_MS` is 200 ms. Register helpers access `DG00X_OFFSET_*` addresses for local/external rate and clock source.
- Dependencies/integration: Uses `snd_fw_transaction()` for device registers, `fw_iso_resources_*()` for channels/bandwidth, `amdtp_dot_*()` to parameterize RX/TX streams, and `amdtp_domain_*()` to start synchronized duplex streaming. Called from PCM and driver probe/update/remove paths.
- Risks: `finish_session()` ignores transaction failures; error recovery assumes best-effort hardware cleanup. `snd_dg00x_stream_start_duplex()` only checks RX running state before adding both streams, so partial-failure recovery depends on `amdtp_domain_stop()` plus session teardown. External-rate read returning `-EBUSY` is treated as desync.
- Study notes: `reserve_duplex()` changes device sample rate only when the first substream appears or the requested rate differs. Locking is split: `mutex` protects stream configuration; `spinlock` protects `dev_lock_count` and hwdep notifications.
