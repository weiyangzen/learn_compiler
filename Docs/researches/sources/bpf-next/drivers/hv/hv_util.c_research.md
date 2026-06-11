# Research: sources/bpf-next/drivers/hv/hv_util.c

Source group: `group-001875-a2685a2a76a1`
Grouped report: `Docs/researches/groups/group-001875-a2685a2a76a1_research.md`

## `sources/bpf-next/drivers/hv/hv_util.c`
- Purpose: umbrella Hyper-V utility driver that binds multiple VMBus IC services: shutdown/restart/hibernate, time sync, heartbeat, KVP, and VSS, and also exposes a PTP clock backed by host time samples.
- Key symbols/config: per-service `hv_util_service` descriptors (`util_shutdown`, `util_timesynch`, `util_heartbeat`, `util_kvp`, `util_vss`); version arrays for shutdown/timesync/heartbeat; module param `timesync_implicit`; `util_probe()/remove()/suspend()/resume()`; service callbacks `shutdown_onchannelcallback()`, `timesync_onchannelcallback()`, `heartbeat_onchannelcallback()`.
- Dependencies/integration/risk/study notes: integrates subservice files (`hv_kvp.c`, `hv_snapshot.c`) and common helpers like `vmbus_prep_negotiate_resp()`; time sync is the most subtle path because host samples update wall clock and PTP state, with optional implicit sync when the guest lags.
