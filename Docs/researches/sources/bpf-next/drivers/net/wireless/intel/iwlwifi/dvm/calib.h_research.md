# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/dvm/calib.h

Source group: `group-002801-859f9dc788a3`
Grouped report: `Docs/researches/groups/group-002801-859f9dc788a3_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/dvm/calib.h`
- Purpose: narrow public header for the calibration module.
- Important symbols/configuration: exports four functions only: `iwl_chain_noise_calibration()`, `iwl_sensitivity_calibration()`, `iwl_init_sensitivity()`, and `iwl_reset_run_time_calib()`.
- Dependencies: includes `dev.h` and `commands.h`, indicating that callers need both driver-private state and uCode command definitions when integrating calibration support.
- Integration role: separates calibration implementation from consumers elsewhere in DVM code; its minimal API suggests callers are expected to trigger init, periodic runtime calibration, and reset paths, but not manipulate internals directly.
- Risks: no local comments about sequencing or locking, so correct use depends on outside knowledge; this header intentionally exposes behavior without exposing the state machine.
- Study notes: this file is mainly a boundary marker. The real semantics live in `calib.c` and the sensitivity/PHY command structures in `commands.h`.
