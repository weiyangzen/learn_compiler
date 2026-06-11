# Research: sources/bpf-next/drivers/net/wireless/intel/iwlegacy/4965-calib.c

Source group: `group-002796-faad297cae61`
Grouped report: `Docs/researches/groups/group-002796-faad297cae61_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlegacy/4965-calib.c`
- Purpose: calibration framework for a different chipset generation (4965), covering runtime sensitivity tuning and chain-noise/antenna calibration based on firmware statistics.
- Important symbols/configuration: `struct stats_general_data` is a local extraction helper; `il4965_sens_energy_cck()` and `il4965_sens_auto_corr_ofdm()` adjust false-alarm/sensitivity thresholds; `il4965_sensitivity_write()` emits `C_SENSITIVITY`; `il4965_chain_noise_calibration()` accumulates beacon stats and derives disconnected antennas plus differential gain; `il4965_gain_computation()` sends `IL_PHY_CALIBRATE_DIFF_GAIN_CMD`.
- Dependencies: uses common calibration-related fields in `struct il_priv` (`sensitivity_data`, `chain_noise_data`, `hw_params.sens`, `cfg->chain_noise_num_beacons`) and 4965-specific headers/constants from `4965.h`; submits commands through the shared command path.
- Integration role: although outside the 3945 implementation, it shows the shared iwlegacy architecture where chipset-specific files plug calibration algorithms into common stats delivery and command submission. It is a useful contrast because 3945 power/rate logic lives elsewhere and is simpler.
- Risks: threshold-heavy control loops are sensitive to firmware stats validity and association state; many calculations depend on monotonically increasing counters and band/channel matching; antenna-disconnect logic explicitly works around suspicious all-zero reports, which signals hardware/firmware fragility.
- Study notes: this file is worth reading only as neighboring architecture context, not as direct 3945 behavior. Focus on how it consumes periodic stats and mutates shared calibration state, since the same driver family pattern appears in 3945 power management.
