# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/ptp.c

Source group: `group-002812-1184ddbc707f`
Grouped report: `Docs/researches/groups/group-002812-1184ddbc707f_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/ptp.c`
- Purpose: exposes a PTP hardware clock backed by the device GP2 timer, including time reads, frequency/delta adjustments, wrap tracking, and firmware-assisted cross-timestamps.
- Important constants: `PTP_SCALE_FACTOR` models scaled ppm with 16 fractional bits; `IWL_PTP_GP2_WRAP`, `IWL_PTP_WRAP_TIME`, and `IWL_PTP_WRAP_THRESHOLD_USEC` govern wrap detection and maintenance work.
- Time model: `iwl_mld_ptp_get_adj_time()` converts base GP2 time to adjusted nanoseconds using `scale_update_gp2`, `scale_update_adj_time_ns`, `delta`, `scaled_freq`, and `wrap_counter`; `iwl_mld_ptp_update_new_read()` detects wraparound versus stale reads.
- Kernel integration: `iwl_mld_ptp_init()` fills `ptp_clock_info`, registers `iwlwifi-PTP`, and installs `gettime64`, `adjtime`, `adjfine`, and `getcrosststamp`; `iwl_mld_ptp_remove()` unregisters and cancels delayed work.
- Firmware ABI role: `iwl_mld_get_crosstimestamp_fw()` sends `WNM_PLATFORM_PTM_REQUEST_CMD` with `CMD_WANT_SKB` and parses `iwl_synced_time_rsp` to obtain synchronized GP2 and platform timestamps.
- Risks/study notes: GP2 is read in microseconds but some firmware responses expose 10 ns units and are down-converted. Correctness depends on locking around adjustment state and on periodic delayed work to avoid silent wrap loss.
