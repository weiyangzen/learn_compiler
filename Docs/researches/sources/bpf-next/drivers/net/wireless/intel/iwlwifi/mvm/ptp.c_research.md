# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/ptp.c

Source group: `group-002817-c7f42fad7e6a`
Grouped report: `Docs/researches/groups/group-002817-c7f42fad7e6a_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/ptp.c`

Purpose: implements PTP/PHC support for iwlwifi by converting the device GP2 clock into adjusted nanoseconds, registering a PHC clock, exposing cross-timestamps, and tracking GP2 wraparound/frequency adjustment.

Important symbols/configuration:
- Core constants: `IWL_PTP_GP2_WRAP`, `SCALE_FACTOR`, `IWL_PTP_WRAP_THRESHOLD_USEC`, `IWL_PTP_GET_CROSS_TS_NUM`.
- `iwl_mvm_ptp_update_new_read()` updates `last_gp2` and `wrap_counter`, distinguishing wraparound from stale reads.
- `iwl_mvm_ptp_get_adj_time()` converts base GP2 time to adjusted nanoseconds using `scale_update_gp2`, `scale_update_adj_time_ns`, `scaled_freq`, and `delta`.
- Cross-timestamp acquisition has two paths:
  - `iwl_mvm_get_crosstimestamp_fw()` uses firmware synced-time command,
  - `iwl_mvm_phc_get_crosstimestamp_loop()` samples host/device times repeatedly and keeps the smallest observed delta.
- PTP clock ops are `getcrosststamp`, `adjfine`, `adjtime`, `gettime64`, `settime64` (unsupported).
- `iwl_mvm_ptp_init()` registers `ptp_clock_info` as `"iwlwifi-PTP"`; `iwl_mvm_ptp_remove()` unregisters it and clears state.

Dependencies:
- Uses `iwl_mvm_send_cmd()` for synced-time firmware requests, `iwl_mvm_get_sync_time()` / `iwl_mvm_get_systime()` for local sampling, Linux PTP APIs, and firmware capability `IWL_UCODE_TLV_CAPA_SYNCED_TIME`.

Integration role:
- Provides hardware timestamping support to upper layers via PHC registration, backed by firmware or register-based device time.
- Lives off `mvm->ptp_data` defined in `mvm.h`.

Risks:
- Wraparound handling is stateful and only approximate; stale GP2 vs wraparound discrimination uses a threshold heuristic.
- `adjfine()` resets `wrap_counter` and `delta` after recalculating the reference point; ordering is important and explicitly documented.
- Logging is verbose (`IWL_INFO` in crosstimestamp path), which may matter in frequent timestamp queries.

Study notes:
- The time model is “device GP2 in usec, scaled into ns, plus offset and frequency adjustment”.
- Read `iwl_mvm_ptp_get_adj_time()` and `iwl_mvm_ptp_adjfine()` together; they define the clock discipline behavior.
