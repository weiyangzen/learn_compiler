# Research: sources/bpf-next/drivers/net/wireless/ath/ath6kl/recovery.c

Source group: `group-002751-e7a5cd6f70e8`
Grouped report: `Docs/researches/groups/group-002751-e7a5cd6f70e8_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath6kl/recovery.c`
- Purpose: firmware error detection and restart orchestration, including heartbeat polling and deferred recovery work.
- Important symbols/config: `ath6kl_recovery_err_notify()` sets reason bits in `fw_recovery.err_reason` and queues `recovery_work`. `ath6kl_recovery_hb_timer()` sends WMI challenge/response heartbeats and triggers recovery after `ATH6KL_HB_RESP_MISS_THRES` misses. `RECOVERY_CLEANUP` gates suspend/remove races.
- Dependencies: depends on init-layer restart (`ath6kl_init_hw_restart()`), WMI heartbeat command (`ath6kl_wmi_get_challenge_resp_cmd()`), workqueues, timers, and device state flags from `core.h`.
- Integration role: sits above transport and runtime layers as the self-healing mechanism. On failure it transitions `ar->state` to `ATH6KL_STATE_RECOVERY`, stops the heartbeat timer, restarts hardware, clears some fault flags, and resumes polling.
- Risks: state transitions are simple and mostly flag-based; concurrent suspend/remove/recovery paths can race if callers do not honor `RECOVERY_CLEANUP` and `ATH6KL_STATE_RECOVERY`. Error reasons are accumulated as bits but only reset opportunistically.
- Study notes: read together with `init.c` stop/start functions and `txrx.c` queue-full recovery trigger. The recovery path is intentionally minimal: it does not reconstruct state itself, it relies on full restart to do so.
